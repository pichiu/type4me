# Type4Me 系統架構文件

> 產出日期：2026-04-10  
> 原始碼版本：v1.8.1  
> 平台：macOS 14.0+ (Sonoma)，Swift 5 / tools 6.2，SPM

---

## 1. 高層架構

Type4Me 是一款 macOS 選單列應用，採用**單一可執行檔 + Plugin 架構**設計：主進程（Swift）負責音訊擷取、UI 與文字注入；ASR 引擎與 LLM 廠商均以可插拔 Plugin 方式接入；本地 Qwen3-ASR 校準引擎作為 sidecar Python 進程，透過 WebSocket 與主進程通訊。

```mermaid
graph TB
    subgraph macOS["macOS Process"]
        subgraph UI["UI Layer (@MainActor)"]
            MenuBar["MenuBarExtra\n選單列圖示"]
            FloatingBar["FloatingBarController\n懸浮錄音條 NSPanel"]
            SettingsWin["Settings Window\n設定視窗"]
            AppState["AppState\n@Observable 全域狀態"]
        end

        subgraph Input["Input"]
            HotkeyMgr["HotkeyManager\nCGEventTap 全域熱鍵"]
        end

        subgraph Session["Session Layer (actor)"]
            RecSession["RecognitionSession\n錄音→ASR→LLM→注入 狀態機"]
        end

        subgraph Audio["Audio"]
            AudioEngine["AudioCaptureEngine\nAVCaptureSession 16kHz PCM16-LE"]
            AudioBuf["AudioChunkBuffer\n連線期間暫存"]
        end

        subgraph ASRLayer["ASR Plugin System"]
            Registry["ASRProviderRegistry\n工廠 + 能力聲明"]
            LocalASR["SenseVoiceASRClient\nsherpa-onnx 原生串流\n#if HAS_SHERPA_ONNX"]
            Qwen3Client["SenseVoiceWSClient\nQwen3 WebSocket 客戶端"]
            CloudASR["Cloud ASR Clients\nVolc/Deepgram/AssemblyAI/\nElevenLabs/Soniox/Bailian/\nBaidu/OpenAI/Apple"]
        end

        subgraph LLMLayer["LLM Layer"]
            LLMRegistry["LLMProviderRegistry"]
            DoubaoClient["DoubaoChatClient\nOpenAI-compatible (10 廠商)"]
            ClaudeClient["ClaudeChatClient\nAnthropic API"]
        end

        subgraph Injection["Injection"]
            InjEngine["TextInjectionEngine\nNSPasteboard + Cmd+V"]
        end

        subgraph Storage["Storage"]
            Keychain["KeychainService\n安全憑證"]
            HistoryDB["HistoryStore\nSQLite3 (actor)"]
            UserDefs["UserDefaults\n熱詞/片段/模式"]
        end

        subgraph Services["Services"]
            SvrMgr["SenseVoiceServerManager\nPython 進程生命週期"]
            ModelMgr["ModelManager\n模型下載/驗證"]
        end
    end

    subgraph Sidecar["Sidecar Process (Python 3.12)"]
        Qwen3Svr["qwen3-asr-server/server.py\nFastAPI + uvicorn WebSocket\nMLX Metal GPU"]
    end

    subgraph External["External Cloud APIs"]
        CloudProviders["Volcano / Deepgram / AssemblyAI\nElevenLabs / Soniox / Bailian\nBaidu / OpenAI / Apple"]
        LLMProviders["Doubao / Claude / Kimi / DeepSeek\nGemini / Ollama / ..."]
    end

    HotkeyMgr -->|onStart/onStop callback| RecSession
    RecSession --> AudioEngine
    AudioEngine -->|PCM chunks| AudioBuf
    AudioBuf -->|flush on connect| RecSession
    RecSession --> Registry
    Registry --> LocalASR
    Registry --> Qwen3Client
    Registry --> CloudASR
    LocalASR -.->|sherpa-onnx C API| LocalASR
    Qwen3Client -->|WebSocket ws://localhost:PORT| Qwen3Svr
    CloudASR -->|WebSocket / REST HTTPS| CloudProviders
    RecSession --> LLMRegistry
    LLMRegistry --> DoubaoClient & ClaudeClient
    DoubaoClient & ClaudeClient -->|HTTPS REST| LLMProviders
    RecSession --> InjEngine
    InjEngine -->|NSPasteboard + CGEvent| macOS
    SvrMgr -->|spawn/kill Process| Qwen3Svr
    RecSession -->|onASREvent callback| AppState
    AppState --> MenuBar & FloatingBar
```

---

## 2. 元件清單

| 元件 | 職責 | 關鍵檔案 | 上游依賴 | 下游依賴 |
|------|------|---------|---------|---------|
| **AppDelegate** | 應用啟動序列、依賴組裝、事件橋接 | `Type4MeApp.swift:46-250` | — | RecognitionSession, AppState, HotkeyManager |
| **AppState** | `@Observable` UI 狀態（@MainActor）；`ProcessingMode` 定義與內建列表 | `UI/AppState.swift` | RecognitionSession (callback) | SwiftUI Views |
| **HotkeyManager** | `CGEventTap` 全域熱鍵；Hold / Toggle 兩種風格；ESC abort；health check timer | `Input/HotkeyManager.swift` | Accessibility 權限 | RecognitionSession |
| **RecognitionSession** | 核心 `actor` 狀態機（idle→starting→recording→finishing→injecting/postProcessing→idle）；session generation 防殭屍；推測性 LLM | `Session/RecognitionSession.swift` | AudioCaptureEngine, ASRProviderRegistry, LLMProviderRegistry, TextInjectionEngine | AppState (via callback), HistoryStore |
| **AudioCaptureEngine** | `AVCaptureSession` 16kHz mono PCM16-LE；`onAudioChunk` callback；`getRecordedAudio()` 取完整音訊 | `Audio/AudioCaptureEngine.swift` | AVFoundation | RecognitionSession |
| **AudioChunkBuffer** | 連線期間音訊暫存，連線完成後批量 flush | `Audio/AudioChunkBuffer.swift` | — | RecognitionSession |
| **ASRProviderRegistry** | Provider → (configType, createClient, capabilities) 工廠映射；`resolvedMode()` 處理 Provider 限制 | `ASR/ASRProviderRegistry.swift` | — | 所有 ASR clients |
| **SpeechRecognizer** | Protocol（`connect/sendAudio/endAudio/disconnect/events`）；`AsyncStream<RecognitionEvent>` 事件流 | `ASR/SpeechRecognizer.swift` | — | 所有 ASR clients |
| **SenseVoiceASRClient** | 本地串流 ASR；sherpa-onnx C API；Silero VAD；`#if HAS_SHERPA_ONNX` 條件編譯；跳過前 6400 samples 防止開始音干擾 | `ASR/SenseVoiceASRClient.swift` | sherpa-onnx.xcframework | RecognitionSession |
| **SenseVoiceWSClient** | Qwen3 校準 WebSocket 客戶端；incremental speculative transcription；debounce | `ASR/SenseVoiceWSClient.swift` | SenseVoiceServerManager | RecognitionSession |
| **SenseVoiceServerManager** | Python sidecar 進程啟動/停止/健康檢查；PID 檔案；動態埠分配；熱詞同步 | `Services/SenseVoiceServerManager.swift` | Python 3.12 venv | SenseVoiceWSClient |
| **Cloud ASR Clients** | 各廠商 WebSocket/REST 客戶端（含廠商協議解析） | `ASR/Volc/Deepgram/AssemblyAI/...ASRClient.swift` | URLSession WebSocket | RecognitionSession |
| **TextInjectionEngine** | `ClipboardSnapshot` 安全擷取（跳過 lazy providers）→ 寫入 NSPasteboard → 模擬 Cmd+V → 150ms 後恢復 | `Injection/TextInjectionEngine.swift` | NSPasteboard, CGEvent, AX API | — |
| **LLMProviderRegistry** | LLM 廠商 → client 工廠映射 | `LLM/LLMProviderRegistry.swift` | — | DoubaoChatClient, ClaudeChatClient |
| **DoubaoChatClient** | OpenAI-compatible API；支援 10 個廠商；去除 `<think>` 標籤 | `LLM/DoubaoChatClient.swift` | URLSession | 各雲端 LLM |
| **HistoryStore** | SQLite3 `actor`；識別歷史記錄讀寫；`migrateCharacterCounts()` | `Database/HistoryStore.swift` | SQLite3 C API | — |
| **KeychainService** | Keychain（安全欄位）+ JSON 混合憑證儲存；首次遷移 | `Services/KeychainService.swift` | macOS Keychain | RecognitionSession, AppDelegate |
| **ModelManager** | 模型下載（可恢復，delegate-based URLSession）；進度追蹤；驗證 | `Services/ModelManager.swift` | URLSession, GitHub Releases | SenseVoiceASRClient |

---

## 3. 分層設計 / Module Boundary

```
┌─────────────────────────────────────────────────────────────────┐
│  Presentation Layer  (@MainActor)                               │
│  AppState · MenuBarContent · FloatingBar · Settings · Setup     │
├─────────────────────────────────────────────────────────────────┤
│  Application / Orchestration Layer  (actor)                     │
│  RecognitionSession  (狀態機 + 依賴協調)                         │
│  HotkeyManager  (系統事件入口)                                   │
├───────────────────────┬─────────────────────────────────────────┤
│  ASR Domain           │  LLM Domain                             │
│  ASRProviderRegistry  │  LLMProviderRegistry                    │
│  SpeechRecognizer     │  LLMClient protocol                     │
│  ├ Local (sherpa/Qwen)│  ├ DoubaoChatClient (OpenAI compat.)    │
│  └ Cloud (8 providers)│  └ ClaudeChatClient (Anthropic)         │
├───────────────────────┴─────────────────────────────────────────┤
│  Infrastructure Layer                                            │
│  AudioCaptureEngine · TextInjectionEngine · HistoryStore        │
│  KeychainService · ModelManager · SenseVoiceServerManager       │
└─────────────────────────────────────────────────────────────────┘
```

**Module boundary 原則**：
- Presentation 不直接持有 ASR / LLM client；只透過 `RecognitionSession` 的 callback 接收事件
- `RecognitionSession` 不知道具體廠商實作，只依賴 `SpeechRecognizer` protocol 和 `LLMClient` protocol
- ASR domain 與 LLM domain 完全獨立，無橫向依賴
- Infrastructure 元件均為 `actor` 或 `Sendable`，不依賴 UI

---

## 4. 通訊模式

| 通訊路徑 | 模式 | 機制 |
|---------|------|------|
| HotkeyManager → RecognitionSession | async callback | `@Sendable () async -> Void` closure，CGEventTap 觸發後呼叫 |
| AudioCaptureEngine → AudioChunkBuffer | sync callback | `onAudioChunk: (Data) -> Void`（AVCaptureSession 音訊 queue） |
| RecognitionSession → ASR Client | actor-isolated async | `await client.connect/sendAudio/endAudio` |
| ASR Client → RecognitionSession | async stream | `AsyncStream<RecognitionEvent>`，`for await event in events` 消費 |
| SenseVoiceWSClient → Qwen3 Server | WebSocket | `URLSessionWebSocketTask`，送 PCM binary，收 JSON transcript |
| Cloud ASR Clients → 各雲端 | WebSocket / REST | 廠商協議（Binary header + JSON payload，廠商不同） |
| RecognitionSession → AppState (UI) | @MainActor callback | `onASREvent: @Sendable (RecognitionEvent) -> Void`，AppDelegate 橋接 actor isolation |
| RecognitionSession → LLM Client | async/await | `await llmClient.process(text:prompt:config:)` |
| NotificationCenter 事件 | pub-sub | `modesDidChange / asrProviderDidChange / historyStoreDidChange` 等，跨元件鬆耦合 |
| TextInjectionEngine → 目標 App | sync + async | 同步寫 pasteboard + dispatch CGEvent；150ms 後 async 恢復剪貼板 |
| URL Scheme | 外部觸發 | `type4me://reload-vocabulary` → `SenseVoiceServerManager.syncHotwordsAndRestart()` |

**Actor Isolation 設計**：`RecognitionSession`、`SenseVoiceServerManager`、`HistoryStore`、`SenseVoiceASRClient`、`SenseVoiceWSClient` 均為 `actor`，確保共享狀態的 thread safety。`AppState` 標注 `@MainActor`，僅在主線程更新 UI。

---

## 5. 關鍵設計決策與 Trade-off

### 5.1 先錄音後連線（Zero-latency start）

`RecognitionSession.swift:247-265`：`audioEngine.start()` 在 WebSocket `connect()` **之前**執行。連線期間音訊寫入 `AudioChunkBuffer`，連線完成後批量 flush。

**Trade-off**：消除 ~1s 感知延遲，代價是連線失敗時已錄製的音訊被丟棄，且 buffer 可能累積過多音訊（音訊落後於語音）。

### 5.2 Session Generation（防殭屍任務）

`RecognitionSession.swift:97-98`：每次 `startRecording()` 遞增 `sessionGeneration`。長時間 Task 在每個 `await` 點後以 `guard sessionGeneration == myGeneration` 自我驗證。

**Trade-off**：防止舊 session 回調污染新 session，代價是每個 async 邊界都需要手動插入 guard check（樣板程式碼）。

### 5.3 推測性 LLM（Speculative LLM）

錄音中，ASR 一段時間無更新時啟動 LLM 預處理。停止時比對：若最終 ASR 文字 == 推測輸入，直接重用結果，大幅降低感知延遲。

**Trade-off**：可能浪費 LLM API 呼叫（若最終 ASR 結果不同）；批次 ASR 模式（OpenAI）不支援此優化。

### 5.4 雙引擎本地 ASR

SenseVoice（sherpa-onnx 原生）提供即時串流 partial results；Qwen3-ASR（Python/MLX）在完整音訊上執行高精度最終校準。`RecognitionTranscript.authoritativeText` 優先顯示 Qwen3 結果。

**Trade-off**：需要管理 Python sidecar 進程（生命週期、健康檢查、埠衝突），且 Qwen3 僅支援 Apple Silicon。Intel Mac 自動降級為純 SenseVoice 或雲端 ASR。

### 5.5 剪貼板注入安全設計

`TextInjectionEngine` 的 `ClipboardSnapshot` 只擷取 `.string`、`.URL`、`.html` 等安全類型，明確跳過圖片、RTF、file promises，避免觸發第三方 App 的 lazy data providers 阻塞主線程。

**Trade-off**：恢復時只能還原文字類型剪貼板，Rich content（圖片等）在注入後會遺失。

### 5.6 條件式 sherpa-onnx 依賴

`Package.swift` 執行期偵測 `sherpa-onnx.xcframework/Info.plist` 是否存在，動態決定是否連結 `HAS_SHERPA_ONNX`。

**Trade-off**：允許不建置 sherpa 也能編譯（Cloud-only 模式），但本地串流 ASR 與標點恢復功能不可用；讓 CI/CD 複雜化，且 xcframework（156MB）無法推送至 GitHub public fork（無 LFS）。

### 5.7 憑證混合儲存

安全欄位（API key）存 Keychain；非安全欄位（model、language 等）存 JSON 檔（`~/.../credentials.json`，chmod 0600）。

**Trade-off**：比純 JSON 更安全，但首次啟動需執行 `migrateIfNeeded()` 遷移舊版資料；GUI 啟動的 App 無法讀取 shell env vars，**不能**用 `~/.zshrc` 配置憑證。

---

## 6. 核心流程 Sequence Diagram：錄音 → ASR → LLM → 注入

```mermaid
sequenceDiagram
    actor User
    participant HK as HotkeyManager
    participant RS as RecognitionSession (actor)
    participant AE as AudioCaptureEngine
    participant BUF as AudioChunkBuffer
    participant REG as ASRProviderRegistry
    participant ASR as SpeechRecognizer<br/>(Cloud / Local)
    participant LLM as LLMClient
    participant INJ as TextInjectionEngine
    participant UI as AppState (@MainActor)

    User->>HK: 按下熱鍵 (Hold/Toggle)
    HK->>RS: startRecording(mode:) [async]

    RS->>RS: sessionGeneration += 1
    RS->>RS: state = .starting
    RS->>UI: (callback) AppState.startRecording()

    Note over RS,BUF: Phase 1 — 立即開始錄音，<br/>WebSocket 連線非同步進行

    RS->>AE: audioEngine.start()
    AE-->>BUF: onAudioChunk(data) [連線期間暫存]
    RS->>RS: state = .recording
    RS->>UI: onASREvent(.ready) → 播放開始音

    RS->>REG: createClient(for: provider)
    REG-->>RS: ASR client instance

    RS->>ASR: connect(config:options:) [await]

    Note over RS,BUF: Phase 3 — 連線完成，flush buffer

    RS->>BUF: drain()
    BUF-->>ASR: sendAudio(bufferedChunks) [批量]

    loop 錄音中
        AE->>ASR: sendAudio(chunk) [即時]
        ASR-->>RS: events: .transcript(partial)
        RS->>UI: onASREvent(.transcript) → FloatingBar 顯示 partial
        opt 推測性 LLM (debounce)
            RS->>LLM: process(partialText, prompt) [async]
            LLM-->>RS: speculativeResult
        end
    end

    User->>HK: 放開熱鍵 / 再次按下
    HK->>RS: stopRecording() [async]

    RS->>AE: audioEngine.stop()
    RS->>ASR: endAudio() [await]
    ASR-->>RS: events: .transcript(final, isFinal: true)
    RS->>ASR: disconnect()
    RS->>RS: state = .finishing

    alt 無 LLM 模式 (mode.prompt 為空)
        RS->>RS: state = .injecting
    else 有 LLM 模式
        RS->>RS: state = .postProcessing
        alt 推測結果可重用 (ASR == speculativeInput)
            RS->>RS: 直接使用 speculativeResult
        else 需重新呼叫
            RS->>LLM: process(finalText, expandedPrompt) [await]
            LLM-->>RS: processedText
        end
        RS->>UI: onASREvent(.processingResult(text))
        RS->>RS: state = .injecting
    end

    alt injectionAborted == false
        RS->>INJ: inject(finalText)
        INJ->>INJ: ClipboardSnapshot.capture()
        INJ->>INJ: NSPasteboard.setString(text)
        INJ->>INJ: CGEvent Cmd+V simulate
        INJ-->>RS: InjectionOutcome.inserted
        INJ->>INJ: [150ms後] ClipboardSnapshot.restore()
    else ESC 已按下
        Note over RS,INJ: 跳過注入，僅保存歷史
    end

    RS->>RS: historyStore.save(...)
    RS->>UI: onASREvent(.finalized(text, outcome))
    RS->>RS: state = .idle
```

---

## 附錄：主要檔案速查

| 功能 | 檔案路徑 |
|------|---------|
| 應用入口 + 啟動序列 | `Type4Me/Type4MeApp.swift` |
| 核心狀態機 | `Type4Me/Session/RecognitionSession.swift` |
| ASR Provider 抽象 | `Type4Me/ASR/ASRProvider.swift` |
| ASR 工廠 + 能力聲明 | `Type4Me/ASR/ASRProviderRegistry.swift` |
| SpeechRecognizer Protocol | `Type4Me/ASR/SpeechRecognizer.swift` |
| 本地 sherpa-onnx 串流 | `Type4Me/ASR/SenseVoiceASRClient.swift` |
| Qwen3 校準 WebSocket | `Type4Me/ASR/SenseVoiceWSClient.swift` |
| Python sidecar 管理 | `Type4Me/Services/SenseVoiceServerManager.swift` |
| 文字注入 | `Type4Me/Injection/TextInjectionEngine.swift` |
| LLM Protocol + 廠商 | `Type4Me/LLM/LLMClient.swift`, `LLMProviderRegistry.swift` |
| 全域狀態 + 模式定義 | `Type4Me/UI/AppState.swift` |
| 音訊擷取 | `Type4Me/Audio/AudioCaptureEngine.swift` |
| 憑證混合儲存 | `Type4Me/Services/KeychainService.swift` |
| 模型下載管理 | `Type4Me/Services/ModelManager.swift` |
| sherpa-onnx C API 橋接 | `Type4Me/Bridge/SherpaOnnxBridge.swift` |
| Qwen3 Python 服務 | `qwen3-asr-server/server.py` |
