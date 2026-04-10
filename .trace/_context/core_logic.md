# 核心領域邏輯 — Type4Me

## 系統的「心臟」

Type4Me 有三個核心邏輯中心：

1. **RecognitionSession** — 整個 ASR pipeline 狀態機
2. **ASRProvider plugin 系統** — 多廠商可插拔架構
3. **雙引擎本地 ASR** — SenseVoice 串流 + Qwen3 校準

---

## 1. RecognitionSession：狀態機設計

`Type4Me/Session/RecognitionSession.swift`

### SessionState 轉換

```
idle
 │
 ├─ startRecording() ──▶ starting ──▶ recording
 │                                       │
 │                                    stopRecording()
 │                                       │
 │                                    finishing
 │                                       │
 │                         ┌────────────┴────────────┐
 │                         │                          │
 │                    (無 LLM 模式)            (有 LLM 模式)
 │                         │                          │
 │                      injecting              postProcessing
 │                         │                          │
 │                         └──────────┬───────────────┘
 │                                    │
 ◀───────────────────────────────── idle
```

### 關鍵設計決策

**Session Generation（防殭屍任務）**
```swift
// RecognitionSession.swift:97-98
private var sessionGeneration: Int = 0
```
每次 `startRecording()` 遞增 `sessionGeneration`。所有長時間運行的 Task 在每個 await 點後都用 `guard sessionGeneration == myGeneration` 確認自己還有效，防止舊 session 的回調污染新 session。

**先錄音後連線（Zero-latency start）**
```swift
// RecognitionSession.swift:248-280
// ── Phase 1: Start recording immediately (before ASR connects) ──
let audioBuffer = AudioChunkBuffer()
try audioEngine.start()
state = .recording

// ── Phase 2: Connect ASR (audio is already recording) ──
try await client.connect(config: config, options: requestOptions)

// ── Phase 3: Flush buffer → switch to live pipeline ──
let bufferedChunks = audioBuffer.drain()
```
錄音立即開始，WebSocket 連線是非同步的。連線期間產生的音訊暫存在 `AudioChunkBuffer`，連線完成後批量 flush。

**推測性 LLM**
```swift
// 錄音中，ASR 一段時間無更新時觸發
private var speculativeLLMTask: Task<String?, Never>?
// 停止時比較：若最終 ASR == 推測輸入，直接重用結果
```

**注入可中止性（ESC abort）**
```swift
// RecognitionSession.swift:384-387
func abortInjection() {
    injectionAborted = true
}
// stopRecording 中：若 injectionAborted = true，跳過 TextInjectionEngine.inject()
// 但仍保存到歷史記錄和剪貼板
```

---

## 2. ASRProvider Plugin 系統

### 三層結構

```
ASRProvider enum (識別身份)
    │
    ├── ASRProviderConfig protocol (描述憑證欄位)
    │   └── 每廠商實作：VolcanoASRConfig, DeepgramASRConfig, ...
    │
    ├── ASRProviderRegistry (工廠 + 能力聲明)
    │   └── static let all: [ASRProvider: ProviderEntry]
    │
    └── SpeechRecognizer protocol (執行識別)
        └── 每廠商實作：VolcASRClient, DeepgramASRClient, ...
```

### ASRProviderCapabilities 設計

```swift
// ASRProviderRegistry.swift:1-25
struct ASRProviderCapabilities {
    let isAvailable: Bool
    let isStreaming: Bool      // false = 只在 endAudio() 才有結果（批次）
    let audioInput: ASRAudioInputKind  // .pcmData 或 .pcmBuffer
}
```

**重要影響**：`isStreaming = false` 的廠商（如 OpenAI）：
- `stopRecording()` 的 `endAudioTimeout` 從 3s 延長至 60s
- 批次請求送完整音訊，不能使用推測性 LLM
- 快速模式下不支援

### CredentialField 動態 UI

```swift
// ASRProvider.swift:55-75
struct CredentialField {
    let key: String
    let label: String
    let isSecure: Bool      // true → Keychain 儲存
    let options: [FieldOption]  // 非空 → 下拉選單
    let allowCustomInput: Bool  // 允許自定義輸入
}
```

設定頁的 ASR/LLM 表單完全由 `credentialFields` 動態生成，新增廠商不需要修改 UI 程式碼。

### 廠商實作狀態

| 廠商 | 模式 | createClient | 備註 |
|------|------|-------------|------|
| sherpa | batch (條件編譯) | ✓ (HAS_SHERPA_ONNX) | SenseVoiceASRClient |
| apple | streaming (PCMBuffer) | ✓ | AVSpeechRecognizer |
| volcano | streaming | ✓ | VolcASRClient |
| deepgram | streaming | ✓ | DeepgramASRClient |
| assemblyai | streaming | ✓ | AssemblyAIASRClient |
| elevenlabs | streaming | ✓ | ElevenLabsASRClient |
| soniox | streaming | ✓ | SonioxASRClient |
| bailian | streaming | ✓ | BailianASRClient |
| baidu | streaming | ✓ | BaiduASRClient |
| openai | batch | ✓ | OpenAIASRClient |
| azure/google/aws/aliyun/tencent/iflytek/custom | - | nil | Config only |

---

## 3. SpeechRecognizer Protocol

`Type4Me/ASR/SpeechRecognizer.swift`

```swift
protocol SpeechRecognizer: Sendable {
    func connect(config: any ASRProviderConfig, options: ASRRequestOptions) async throws
    func sendAudio(_ data: Data) async throws
    func sendAudioBuffer(_ buffer: AVAudioPCMBuffer) async throws  // default no-op
    func endAudio() async throws
    func disconnect() async
    var events: AsyncStream<RecognitionEvent> { get async }
}
```

`events` 是 `AsyncStream<RecognitionEvent>`，RecognitionSession 透過 `for await event in events` 消費。

### RecognitionTranscript 設計

```swift
struct RecognitionTranscript {
    let confirmedSegments: [String]  // 已確定的段落
    let partialText: String          // 當前不確定的部分
    let authoritativeText: String    // Qwen3 校準後的最終文字
    let isFinal: Bool

    var composedText: String { confirmedSegments + [partialText] 組合 }
    var displayText: String { authoritativeText ?? composedText }
}
```

這個設計解決了串流 ASR 的重複文字問題：
- 確認的段落固定在 `confirmedSegments`
- 當前的不確定 partial 只在 `partialText`
- UI 顯示 `confirmedSegments + partialText`
- Qwen3 校準結果優先顯示（`authoritativeText`）

---

## 4. TextInjectionEngine：剪貼板注入機制

`Type4Me/Injection/TextInjectionEngine.swift`

```
inject(text)
  │
  ├── 1. FocusedElementSnapshot — AX API 取得焦點元素資訊
  ├── 2. ClipboardSnapshot.capture() — 保存現有剪貼板（只取文字類型，避免觸發 lazy providers）
  ├── 3. NSPasteboard.general.setString(text)
  ├── 4. CGEvent(keyboardEventSource: nil, virtualKey: kVK_ANSI_V, keyDown: true) + .flagsChanged(cmd)
  │   ── 模擬 Cmd+V
  ├── 5. 立即通知 UI 完成 (finalized event)
  └── 6. 150ms 後 ClipboardSnapshot.restore() — 非同步恢復剪貼板
```

**ClipboardSnapshot 的安全設計**：只擷取 `.string`, `.URL`, `.html` 等安全類型，跳過圖片/RTF/file promises，避免觸發其他應用的 lazy data providers 而卡住主線程。

---

## 5. HotkeyManager：CGEventTap

`Type4Me/Input/HotkeyManager.swift`

使用 `CGEventTap` 在系統層面攔截鍵盤事件，支援：
- **Hold style**：按住說話，放開停止（maxHoldDuration: 120s 安全上限）
- **Toggle style**：按一下開始，再按一下停止
- **Cross-mode stop**：正在用模式 A 錄音，按模式 B 的鍵 → 改用模式 B 的 prompt 處理
- **ESC abort**：中止注入但保存歷史
- **Health check timer**：定期確認 event tap 還活著

---

## 6. LLM 多廠商統一介面

```swift
protocol LLMClient: Sendable {
    func process(text: String, prompt: String, config: LLMConfig) async throws -> String
    func warmUp(baseURL: String) async
}
```

**DoubaoChatClient**：OpenAI-compatible API，服務 10 個廠商（doubao/minimax/bailian/kimi/openrouter/openai/gemini/deepseek/zhipu/ollama）

**ClaudeChatClient**：Anthropic API（claude-3-x 系列），需要 `x-api-key` header 而非 `Bearer` token

共同處理：
- `<think>...</think>` 標籤去除（DeepSeek 推理模式）
- `no_think` 參數（關閉不必要的 reasoning，減少延遲）
