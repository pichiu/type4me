# Type4Me API 與介面參考文件

> 版本：基於 v1.8.1 原始碼分析 / 生成日期：2026-04-10

---

## 目錄

1. [SpeechRecognizer Protocol](#1-speechrecognizer-protocol)
2. [ASRProviderConfig Protocol](#2-asrproviderconfig-protocol)
3. [LLMClient Protocol](#3-llmclient-protocol)
4. [ASRRequestOptions](#4-asrrequestoptions)
5. [ProcessingMode Prompt 變數](#5-processingmode-prompt-變數)
6. [RecognitionEvent 事件表](#6-recognitionevent-事件表)
7. [URL Scheme](#7-url-scheme)
8. [NotificationCenter 通知名稱](#8-notificationcenter-通知名稱)
9. [UserDefaults 設定鍵](#9-userdefaults-設定鍵)
10. [WebSocket 協議格式（Volcano 範例）](#10-websocket-協議格式volcano-範例)

---

## 1. SpeechRecognizer Protocol

**定義位置**：`Type4Me/ASR/SpeechRecognizer.swift`

```swift
protocol SpeechRecognizer: Sendable {
    func connect(config: any ASRProviderConfig, options: ASRRequestOptions) async throws
    func sendAudio(_ data: Data) async throws
    func sendAudioBuffer(_ buffer: AVAudioPCMBuffer) async throws
    func endAudio() async throws
    func disconnect() async
    var events: AsyncStream<RecognitionEvent> { get async }
}
```

### 方法說明

| 方法 | 說明 | 備註 |
|------|------|------|
| `connect(config:options:)` | 建立與 ASR 服務的連線（WebSocket 或準備本地引擎） | 失敗時 throw，呼叫端應捕捉並發出 `.error` 事件 |
| `sendAudio(_:)` | 以 PCM Data 送出音訊 chunk（16kHz / 16-bit / mono） | 大多數雲端廠商使用此方法 |
| `sendAudioBuffer(_:)` | 以 AVAudioPCMBuffer 送出音訊（Apple Speech 專用） | Protocol extension 提供空預設實作，僅 Apple 引擎需覆寫 |
| `endAudio()` | 通知 ASR 服務音訊已結束，觸發最終結果 | 批次廠商（OpenAI）在此上傳完整音訊；串流廠商等待最後結果 |
| `disconnect()` | 釋放 WebSocket 連線與相關資源 | 不 throw，async 但安全 |
| `events` | AsyncStream，消費者逐一接收 RecognitionEvent | `get async` 允許惰性初始化 |

### ASRAudioInputKind

```swift
enum ASRAudioInputKind: Sendable, Equatable {
    case pcmData    // 大多數廠商：sendAudio(_ data: Data)
    case pcmBuffer  // Apple Speech：sendAudioBuffer(_ buffer: AVAudioPCMBuffer)
}
```

---

## 2. ASRProviderConfig Protocol

**定義位置**：`Type4Me/ASR/ASRProvider.swift`

```swift
protocol ASRProviderConfig: Sendable {
    static var provider: ASRProvider { get }
    static var displayName: String { get }
    static var credentialFields: [CredentialField] { get }

    init?(credentials: [String: String])
    func toCredentials() -> [String: String]
    var isValid: Bool { get }
}
```

### ASRProvider enum（17 cases）

| 類別 | Case | 顯示名稱 | 有 Client |
|------|------|---------|---------|
| 本地 | `sherpa` | SenseVoice + Qwen3 ASR | 條件編譯（HAS_SHERPA_ONNX） |
| 本地 | `apple` | Apple Speech | ✓ |
| 國際 | `openai` | OpenAI | ✓ 批次 |
| 國際 | `azure` | Azure Speech | 僅 Config |
| 國際 | `google` | Google Cloud STT | 僅 Config |
| 國際 | `aws` | AWS Transcribe | 僅 Config |
| 國際 | `deepgram` | Deepgram | ✓ 串流 |
| 國際 | `assemblyai` | AssemblyAI | ✓ 串流 |
| 國際 | `elevenlabs` | ElevenLabs | ✓ 串流 |
| 國際 | `soniox` | Soniox | ✓ 串流 |
| 中國 | `volcano` | 火山引擎 (Doubao) | ✓ 串流 |
| 中國 | `aliyun` | 阿里云 | 僅 Config |
| 中國 | `bailian` | 阿里云百炼 | ✓ 串流 |
| 中國 | `tencent` | 腾讯云 | 僅 Config |
| 中國 | `baidu` | 百度智能云 | ✓ 串流 |
| 中國 | `iflytek` | 讯飞 | 僅 Config |
| 備用 | `custom` | 自定义 | 僅 Config |

### CredentialField 結構

```swift
struct CredentialField: Sendable, Identifiable {
    let key: String           // UserDefaults / Keychain 鍵名
    let label: String         // UI 顯示標籤
    let placeholder: String   // 輸入框提示文字
    let isSecure: Bool        // true → 存 Keychain；false → 存 credentials.json
    let isOptional: Bool      // false → 必填欄位
    let defaultValue: String  // 預設值（用於重置）
    let options: [FieldOption] // 非空時 UI 渲染 Picker
    let allowCustomInput: Bool // true → Picker 含自由輸入選項
}

struct FieldOption: Sendable {
    let value: String   // 實際儲存值
    let label: String   // UI 顯示文字
}
```

### Config 實作範例

```swift
struct MyProviderASRConfig: ASRProviderConfig {
    static var provider: ASRProvider { .myProvider }
    static var credentialFields: [CredentialField] {[
        CredentialField(key: "apiKey", label: "API Key",
                        placeholder: "sk-...", isSecure: true,
                        isOptional: false, defaultValue: ""),
        CredentialField(key: "language", label: "Language",
                        placeholder: "zh-CN", isSecure: false,
                        isOptional: true, defaultValue: "zh-CN",
                        options: [FieldOption(value: "zh-CN", label: "中文")])
    ]}
    // init?(credentials:)  toCredentials()  isValid
}
```

---

## 3. LLMClient Protocol

**定義位置**：`Type4Me/LLM/LLMClient.swift`

```swift
protocol LLMClient: Sendable {
    func process(text: String, prompt: String, config: LLMConfig) async throws -> String
    func warmUp(baseURL: String) async
}
```

| 方法 | 說明 |
|------|------|
| `process(text:prompt:config:)` | 以 `prompt` 模板和 `text`（ASR 結果）呼叫 LLM，回傳潤色後文字；自動去除 `<think>...</think>` 推理標籤 |
| `warmUp(baseURL:)` | 預熱連線（如建立 TCP 連線、暖快取），不產生輸出 |

### LLMConfig

```swift
struct LLMConfig: Sendable {
    let apiKey: String    // 由 KeychainService 讀取
    let model: String     // 模型 ID（如 "gpt-4o", "claude-3-5-sonnet-20241022"）
    let baseURL: String   // 覆寫端點（空字串 = 使用廠商預設）
}
```

---

## 4. ASRRequestOptions

**定義位置**：`Type4Me/ASR/SpeechRecognizer.swift`

```swift
struct ASRRequestOptions: Sendable, Equatable {
    var enablePunc: Bool = true           // 是否啟用標點恢復
    var hotwords: [String] = []           // 熱詞清單（提升特定詞彙識別率）
    var boostingTableID: String?          // 火山引擎雲端熱詞表 ID（優先於 hotwords）
    var contextHistoryLength: Int = 20    // 上下文歷史長度（影響連續識別連貫性）
    var bypassProxy: Bool = false         // 是否繞過系統代理
}
```

| 欄位 | 類型 | 預設值 | 說明 |
|------|------|--------|------|
| `enablePunc` | `Bool` | `true` | 傳給廠商的標點參數；本地 SherpaOnnx 也用此控制 CT-Transformer |
| `hotwords` | `[String]` | `[]` | 從 `HotwordStorage` 讀取，每廠商格式不同 |
| `boostingTableID` | `String?` | `nil` | 火山專用；非 nil 時跳過 inline hotwords |
| `contextHistoryLength` | `Int` | `20` | 目前僅火山廠商使用 |
| `bypassProxy` | `Bool` | `false` | 由 `ProxyBypassMode.current.bypassASR` 決定 |

### ProxyBypassMode

```swift
enum ProxyBypassMode: String {
    case off   // 不繞過
    case all   // ASR + LLM 都繞過
    case asr   // 只 ASR 繞過
    case llm   // 只 LLM 繞過
}
// UserDefaults key: "tf_bypassProxy"
```

---

## 5. ProcessingMode Prompt 變數

**定義位置**：`Type4Me/LLM/PromptContext.swift`（變數擴展）、`Type4Me/UI/AppState.swift`（模式定義）

Prompt 字串中可使用三個替換變數：

| 變數 | 來源 | 說明 |
|------|------|------|
| `{text}` | `RecognitionSession` | ASR 識別後、Snippet 替換後的最終文字（必有）|
| `{selected}` | `PromptContext.capture()` via AX API | 錄音開始瞬間游標選取的文字（可能為空）|
| `{clipboard}` | `NSPasteboard` | 錄音開始瞬間剪貼板文字內容（可能為空）|

### 內建模式清單

| Mode ID（穩定） | 名稱 | Prompt 使用變數 | 熱鍵 |
|----------------|------|----------------|------|
| `...0001` | 快速模式（Quick Mode） | — （直接輸出，無 LLM）| Right Control |
| `7FC0076F-...` | 語音潤色（Voice Polish） | `{text}` | Option+1 |
| `00000000-...0006` | 智能模式（Smart Mode） | `{text}` | — |
| `5D0A24D4-...` | Prompt 優化 | `{text}` | Option+2 |
| `87AF4048-...` | 英文翻譯 | `{text}` | Option+3 |
| `A3B1D9E7-...` | 命令模式 | `{text}` + `{selected}` + `{clipboard}` | — |

---

## 6. RecognitionEvent 事件表

**定義位置**：`Type4Me/ASR/SpeechRecognizer.swift`

```swift
enum RecognitionEvent: Sendable {
    case ready
    case transcript(RecognitionTranscript)
    case error(Error)
    case completed
    case processingResult(text: String)
    case finalized(text: String, injection: InjectionOutcome)
}
```

| Event | 觸發時機 | AppState 對應動作 |
|-------|---------|-----------------|
| `.ready` | ASR 連線建立完成、麥克風開始接收音訊 | `markRecordingReady()` + 播放開始提示音 |
| `.transcript(RecognitionTranscript)` | 串流廠商每次收到部分或最終識別結果 | `setLiveTranscript(_:)` 更新懸浮條文字 |
| `.error(Error)` | 連線失敗、超時、廠商回傳錯誤等 | `showError(_:)` 顯示錯誤 1.8s 後自動隱藏 |
| `.completed` | 使用者停止錄音且 ASR 已完成處理（無 LLM 後處理時）| `stopRecording()` 轉入 `.processing` 相位 |
| `.processingResult(text:)` | LLM 後處理完成，準備注入 | `showProcessingResult(_:)` 顯示 LLM 結果 |
| `.finalized(text:injection:)` | 文字成功注入目標 App（或複製到剪貼板） | `finalize(text:outcome:)` 轉入 `.done` 相位 |

### RecognitionTranscript 結構

```swift
struct RecognitionTranscript: Sendable, Equatable {
    let confirmedSegments: [String]  // 已確認（最終化）的文字片段
    let partialText: String          // 目前尚未最終化的串流部分
    let authoritativeText: String    // Qwen3 校準結果（優先顯示）
    let isFinal: Bool                // true = 本次為最終結果

    var composedText: String { confirmedSegments.joined() + partialText }
    var displayText: String  { authoritativeText.isEmpty ? composedText : authoritativeText }
}
```

### InjectionOutcome

```swift
enum InjectionOutcome: Sendable, Equatable {
    case inserted          // 成功透過剪貼板 Cmd+V 注入目標 App
    case copiedToClipboard // 無法注入（無焦點或用戶手動複製模式）
}
```

### 事件流程圖（Mermaid）

```mermaid
stateDiagram-v2
    [*] --> Connecting : connect(config:options:)
    Connecting --> Ready : .ready
    Connecting --> Error : .error

    Ready --> Streaming : sendAudio() chunks
    Streaming --> Streaming : .transcript(partial)
    Streaming --> Streaming : .transcript(segment confirmed)

    Streaming --> Finalizing : endAudio()
    Finalizing --> Completed : .completed (直接模式)
    Finalizing --> LLMProcessing : .processingResult(text)
    Finalizing --> Error : .error

    LLMProcessing --> Done : .finalized(text, injection)
    LLMProcessing --> Error : .error

    Completed --> Done : TextInjectionEngine.inject()
    Done --> [*] : disconnect()
    Error --> [*] : disconnect()
```

---

## 7. URL Scheme

**處理位置**：`Type4Me/Type4MeApp.swift`（`application(_:open:)`）

| URL | 動作 | 呼叫者 |
|-----|------|--------|
| `type4me://reload-vocabulary` | `SenseVoiceServerManager.syncHotwordsAndRestart()` — 重新載入熱詞並重啟 Qwen3 Python 伺服器 | Claude Code Skill、外部腳本 |

> ⚠️ 目前只有一個 URL scheme 命令。其他路徑（如 `type4me://settings`）未實作。

---

## 8. NotificationCenter 通知名稱

### AppState.swift 定義

| Notification.Name | 原始字串 | 觸發時機 | userInfo |
|-------------------|---------|---------|---------|
| `.modesDidChange` | `"Type4MeModesDidChange"` | 處理模式清單新增、刪除或修改後 | — |
| `.asrProviderDidChange` | `"Type4MeASRProviderDidChange"` | 使用者切換 ASR 廠商後 | — |
| `.hotkeyRecordingDidStart` | `"Type4MeHotkeyRecordingDidStart"` | 設定 UI 進入熱鍵錄製模式 | — |
| `.hotkeyRecordingDidEnd` | `"Type4MeHotkeyRecordingDidEnd"` | 熱鍵錄製結束（確認或取消）| — |
| `.navigateToMode` | `"Type4MeNavigateToMode"` | 從選單列點選模式，要求設定視窗導覽至對應模式 | — |
| `.selectMode` | `"Type4MeSelectMode"` | 從 UI 選取特定模式 | — |

### HistoryStore.swift 定義

| Notification.Name | 原始字串 | 觸發時機 |
|-------------------|---------|---------|
| `.historyStoreDidChange` | `"Type4Me.historyStoreDidChange"` | SQLite history.db 有新增或刪除記錄 |

---

## 9. UserDefaults 設定鍵

所有鍵使用 `tf_` 前綴。**安全憑證（API Key 等）存 Keychain，不在 UserDefaults。**

### 一般設定

| 鍵 | 類型 | 預設值 | 說明 |
|-----|------|--------|------|
| `tf_hasCompletedSetup` | `Bool` | `false` | 設定精靈是否完成 |
| `tf_showDockIcon` | `Bool` | `true` | 是否在 Dock 顯示圖示 |
| `tf_launchAtLogin` | `Bool` | `true` | 登入時自動啟動 |
| `tf_language` | `String` | 系統預設 | 介面語言（`AppLanguage` rawValue） |
| `tf_visualStyle` | `String` | `"timeline"` | 懸浮條視覺風格（`"timeline"` / `"waveform"`）|
| `tf_startSound` | `String` | `"chime"` | 錄音開始音效（`StartSoundStyle` rawValue） |
| `tf_volumeReduction` | `Int` | `-1`（無減少） | 錄音期間系統音量降低百分比（0–100），-1 = 停用 |
| `tf_defaultHotkeyStyle` | `String` | `"toggle"` | 預設熱鍵模式（`"hold"` / `"toggle"`） |
| `tf_didInitialLoginItemSetup` | `Bool` | `false` | 首次登入項目設定完成標記 |

### 剪貼板與文字注入

| 鍵 | 類型 | 預設值 | 說明 |
|-----|------|--------|------|
| `tf_preserveClipboard` | `Bool` | `true` | 注入後是否還原剪貼板原始內容 |
| `tf_stripTrailingPunctuation` | `String` | `"off"` | 去除結尾標點（`"off"` / `"sentence"` / `"always"`）|
| `tf_shortTextExemption` | `String` | `"0"` | 短文字豁免 LLM 處理的字元門檻（"0" = 停用） |

### 代理與網路

| 鍵 | 類型 | 預設值 | 說明 |
|-----|------|--------|------|
| `tf_bypassProxy` | `String` | `"off"` | 繞過代理（`"off"` / `"all"` / `"asr"` / `"llm"`） |

### ASR 設定

| 鍵 | 類型 | 預設值 | 說明 |
|-----|------|--------|------|
| `tf_selectedASRProvider` | `String` | — | 已選 ASR 廠商（`ASRProvider.rawValue`），由 `KeychainService` 管理 |
| `tf_lastBYOKProvider` | `String` | — | 上次使用的 BYOK 廠商 |
| `tf_qwen3FinalEnabled` | `Bool` | `true` | 是否啟用 Qwen3-ASR 最終校準 |
| `tf_sensevoiceEnabled` | `Bool` | `true` | 是否啟用 SenseVoice 串流 |
| `tf_selectedStreamingModel` | `String` | — | 已選的本地串流模型（`ModelManager` 管理） |
| `tf_asrBiasSettings` | `Data` | — | ASR 偏置設定（JSON encoded） |
| `tf_asrUID` | `String` | — | ASR 請求用戶 ID |

### LLM 設定

| 鍵 | 類型 | 預設值 | 說明 |
|-----|------|--------|------|
| `tf_selectedLLMProvider` | `String` | — | 已選 LLM 廠商（`LLMProvider.rawValue`） |

### 火山引擎熱詞同步

| 鍵 | 類型 | 說明 |
|-----|------|------|
| `tf_volcBoostingTableID` | `String` | 雲端熱詞表 ID |
| `tf_volcBuiltinVersion` | `Int` | 本地內建熱詞版本號 |
| `tf_volcHotwordsDirty` | `Bool` | 熱詞是否待同步 |

### 版本更新

| 鍵 | 類型 | 說明 |
|-----|------|------|
| `tf_lastUpdateCheck` | `Date` | 上次版本檢查時間 |
| `tf_lastSeenVersion` | `String` | 上次使用者看到的最新版本號 |

### 資料遷移標記（內部用）

| 鍵 | 說明 |
|-----|------|
| `tf_hotwords_migrated_to_file_v2` | 熱詞已遷移至 JSON 檔案 |
| `tf_snippets_migrated_to_file_v2` | 片段已遷移至 JSON 檔案 |
| `tf_snippetExampleSeeded` | 片段範例資料已初始化 |
| `tf_savedSystemVolume` | 錄音前儲存的系統音量（用於還原） |

---

## 10. WebSocket 協議格式（Volcano 範例）

**定義位置**：`Type4Me/Protocol/VolcProtocol.swift`、`Type4Me/Protocol/VolcHeader.swift`

火山引擎使用**自定義二進制 Frame**（header 固定 12 bytes + 壓縮 JSON payload）。

### 連線端點

```
wss://openspeech.bytedance.com/api/v1/asr
Authorization: Bearer {accessKey}
X-Api-App-Key: {appKey}
X-Api-Access-Key: {accessKey}
X-Api-Resource-Id: {resourceId}
X-Api-Connect-Id: {UUID}
```

### 上行（Client → Server）

**Frame 1：Client Full Request（JSON payload，送出設定）**

```json
{
  "user": { "uid": "<uuid>" },
  "audio": {
    "format": "pcm",
    "codec": "raw",
    "rate": 16000,
    "bits": 16,
    "channel": 1
  },
  "request": {
    "model_name": "bigmodel",
    "enable_punc": true,
    "enable_ddc": true,
    "show_utterances": true,
    "result_type": "full",
    "end_window_size": 3000,
    "context_history_length": 20,
    "boosting_table_id": "<optional>",
    "context": "<hotwords_string_optional>"
  }
}
```

**Frame 2+：Audio-only Frames（binary，16kHz PCM16-LE chunks）**

**最後 Frame：Audio-only + EndFlag（header bit 標記 end of audio）**

### 下行（Server → Client）

```json
{
  "result": {
    "text": "識別文字",
    "utterances": [
      { "text": "片段文字", "definite": true }
    ]
  }
}
```

> `definite: true` 的 utterance 為最終化結果，`false` 為中間串流結果。

### 其他廠商協議摘要

| 廠商 | 協議 | 音訊傳輸格式 | 特殊處理 |
|------|------|------------|---------|
| Deepgram | WebSocket JSON | 裸 binary PCM | Numerals 參數切換數字格式 |
| AssemblyAI | WebSocket JSON | 裸 binary PCM | `ConnectionGate` 避免並發 |
| ElevenLabs | WebSocket JSON | Base64 編碼在 JSON 內 | URL 傳 keyterm（熱詞）|
| Soniox | WebSocket JSON | 裸 binary PCM | endpoint_detection_delay 10s |
| 百炼（Bailian） | WebSocket JSON | 裸 binary PCM | 支援自訂端點（國際版） |
| 百度（Baidu） | WebSocket JSON | 裸 binary PCM | 三段憑證（appId / apiKey / secretKey）|
| OpenAI | REST multipart | 完整 WAV 上傳 | 無串流，timeout 60s |

---

*文件根據原始碼自動分析產出。不確定的資訊已標注 ⚠️ 未驗證。如需更新請重新執行 trace 流程。*
