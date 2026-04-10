# CODEBASE_MAP.md — Type4Me 程式碼地圖

## Annotated Directory Tree

```
type4me/
│
├── Type4Me/                        # 主 Swift 原始碼 (99 個 .swift 檔案)
│   │
│   ├── Type4MeApp.swift            # @main 入口 + AppDelegate + MenuBarContent
│   │                                 AppDelegate: 所有初始化邏輯在此
│   │                                 MenuBarContent: 選單列下拉 UI
│   │
│   ├── ASR/                        # ASR 引擎抽象層與各廠商實作
│   │   ├── ASRProvider.swift       # ASRProvider enum (17 cases) + CredentialField
│   │   ├── ASRProviderRegistry.swift  # ProviderEntry 工廠 + capabilities
│   │   ├── SpeechRecognizer.swift  # Protocol + RecognitionEvent + LLMConfig
│   │   ├── Providers/              # 每廠商 Config 實作 (17 個)
│   │   │   ├── VolcanoASRConfig.swift
│   │   │   ├── DeepgramASRConfig.swift
│   │   │   ├── SherpaASRConfig.swift
│   │   │   └── ...                 # 其他廠商
│   │   ├── VolcASRClient.swift     # 火山串流客戶端
│   │   ├── DeepgramASRClient.swift # Deepgram 串流客戶端
│   │   ├── AssemblyAIASRClient.swift
│   │   ├── ElevenLabsASRClient.swift
│   │   ├── SonioxASRClient.swift
│   │   ├── BailianASRClient.swift
│   │   ├── BaiduASRClient.swift
│   │   ├── OpenAIASRClient.swift   # 批次客戶端 (Whisper)
│   │   ├── AppleASRClient.swift    # Apple Speech (本地串流)
│   │   ├── SenseVoiceASRClient.swift  # sherpa-onnx 原生 (條件編譯)
│   │   ├── SenseVoiceWSClient.swift   # 本地 WebSocket 雙引擎客戶端
│   │   ├── SherpaPunctuationProcessor.swift  # 標點恢復 (可選)
│   │   ├── SonioxAsyncClient.swift    # Soniox 批次回退
│   │   ├── DeepgramConnectionGate.swift
│   │   └── AssemblyAIConnectionGate.swift
│   │
│   ├── Audio/                      # 音訊擷取
│   │   ├── AudioCaptureEngine.swift  # AVCaptureSession, 16kHz PCM16-LE
│   │   └── AudioChunkBuffer.swift    # 連線期間的音訊暫存緩衝
│   │
│   ├── Session/                    # 核心狀態機
│   │   ├── RecognitionSession.swift  # Actor: idle↔recording→finishing→injecting
│   │   └── SoundFeedback.swift       # 開始/停止/錯誤音效
│   │
│   ├── UI/                         # SwiftUI 介面
│   │   ├── AppState.swift            # @Observable 全局 UI 狀態 + ProcessingMode 定義
│   │   ├── DesignSystem.swift        # TF 命名空間：顏色、間距、字型
│   │   ├── Localization.swift        # L() 雙語函數
│   │   ├── WrappingHStack.swift      # 自動換行 HStack
│   │   ├── FloatingBar/            # 懸浮錄音條
│   │   │   ├── FloatingBarPanel.swift  # NSPanel 管理
│   │   │   ├── FloatingBarView.swift   # 即時字幕 UI
│   │   │   └── AudioVisualizer.swift   # 音量視覺化動畫
│   │   └── Settings/               # 設定頁面
│   │       ├── SettingsView.swift      # TabView 容器
│   │       ├── GeneralSettingsTab.swift  # 一般設定
│   │       ├── ModesSettingsTab.swift    # 模式管理
│   │       ├── ModelSettingsTab.swift    # 本地模型下載
│   │       ├── VocabularyTab.swift       # 熱詞 + 片段替換
│   │       ├── HistoryTab.swift          # 識別歷史
│   │       ├── ASRSettingsCard.swift     # ASR 廠商設定卡片
│   │       ├── LLMSettingsCard.swift     # LLM 廠商設定卡片
│   │       ├── HotkeyRecorderView.swift  # 熱鍵錄製元件
│   │       └── QuickCorrectionSheet.swift  # 快速糾錯彈窗
│   │
│   ├── LLM/                        # LLM 客戶端
│   │   ├── LLMProvider.swift         # 12 個廠商 enum + 端點
│   │   ├── LLMProviderRegistry.swift # 廠商 → 客戶端映射
│   │   ├── LLMClient.swift           # Protocol + <think> 標籤處理
│   │   ├── DoubaoChatClient.swift    # OpenAI-compatible (服務 10 個廠商)
│   │   ├── ClaudeChatClient.swift    # Anthropic API
│   │   ├── ASRVariantGenerator.swift # 熱詞候選生成
│   │   ├── PromptContext.swift       # {selected}/{clipboard} 擷取
│   │   └── Providers/
│   │       ├── ClaudeLLMConfig.swift
│   │       └── OpenAICompatibleLLMConfig.swift
│   │
│   ├── Input/
│   │   └── HotkeyManager.swift       # CGEventTap 全域熱鍵 (hold/toggle/cross-mode/ESC)
│   │
│   ├── Injection/
│   │   └── TextInjectionEngine.swift # 剪貼板注入 + 安全恢復
│   │
│   ├── Database/
│   │   └── HistoryStore.swift        # SQLite actor (CRUD + migration)
│   │
│   ├── Services/                   # 後台服務
│   │   ├── SenseVoiceServerManager.swift  # Python 伺服器生命週期
│   │   ├── ModelManager.swift             # 模型下載/驗證/選擇
│   │   ├── KeychainService.swift          # Keychain + JSON 憑證讀寫
│   │   ├── HotwordStorage.swift           # 熱詞 JSON 儲存
│   │   ├── SnippetStorage.swift           # 片段替換儲存
│   │   ├── ModeStorage.swift              # ProcessingMode 持久化
│   │   ├── VolcHotwordSyncManager.swift   # 火山雲端熱詞同步
│   │   ├── VolcBoostingTableManager.swift # 火山 Boosting Table API
│   │   ├── UpdateChecker.swift            # 版本更新檢查
│   │   ├── AppUpdater.swift               # 更新下載安裝
│   │   ├── LocalServerCoordinator.swift   # 本地伺服器協調
│   │   ├── ASRCustomizationStorage.swift  # ASR 個性化設定
│   │   ├── SystemVolumeManager.swift      # 錄音時降低系統音量
│   │   └── DebugFileLogger.swift          # Debug 日誌
│   │
│   ├── Protocol/                   # WebSocket 協議編解碼
│   │   ├── VolcProtocol.swift + VolcHeader.swift
│   │   ├── DeepgramProtocol.swift
│   │   ├── AssemblyAIProtocol.swift
│   │   ├── BailianProtocol.swift
│   │   ├── BaiduProtocol.swift
│   │   ├── ElevenLabsProtocol.swift
│   │   ├── SonioxProtocol.swift
│   │   └── CharacterExtensions.swift
│   │
│   ├── Bridge/
│   │   └── SherpaOnnxBridge.swift  # C API Swift 橋接 (HAS_SHERPA_ONNX 條件編譯)
│   │
│   ├── Permissions/
│   │   └── PermissionManager.swift  # 麥克風 + Accessibility 權限提示
│   │
│   └── Resources/
│       └── Sounds/                 # WAV 音效文件 (waterDrop1/2, keyboard 等)
│
├── Type4MeTests/                   # XCTest 測試
│   └── ...                         # Session/Keychain/HistoryStore 等測試
│
├── qwen3-asr-server/               # Python Qwen3-ASR 側車服務
│   ├── server.py                   # FastAPI WebSocket 伺服器，Metal GPU 推論
│   └── requirements.txt            # mlx-qwen3-asr, fastapi, uvicorn, numpy
│
├── AECTest/                        # 回聲消除實驗 (獨立 SPM 套件，未整合)
├── DoubaoHook/                     # 豆包 App 攔截工具 (Obj-C，開發輔助)
│
├── scripts/
│   ├── deploy.sh                   # 完整部署：編譯+打包+簽名+安裝+啟動
│   ├── package-app.sh              # .app bundle 封裝邏輯（由 deploy.sh 調用）
│   └── build-sherpa.sh             # 從原始碼編譯 sherpa-onnx.xcframework
│
├── docs/                           # 文件
│   ├── plans/                      # 開發計劃文件
│   └── vocabulary-draft.md         # 熱詞草稿（公共詞庫）
│
├── Package.swift                   # SPM 套件定義，條件式 sherpa 依賴
├── CLAUDE.md                       # AI 友好開發指南
├── CHANGELOG.md                    # 版本記錄
└── README.md                       # 面向用戶和 AI Agent 的說明
```

---

## 「我想改 X，要看哪裡？」速查表

| 我想要... | 看這裡 | 關鍵檔案 |
|----------|--------|---------|
| 新增一個 ASR 廠商 | `Type4Me/ASR/Providers/` + `ASRProviderRegistry.swift` | 參考 `DeepgramASRConfig.swift` + `DeepgramASRClient.swift` |
| 新增一個 LLM 廠商 | `Type4Me/LLM/LLMProvider.swift` + `LLMProviderRegistry.swift` | 若 OpenAI-compatible，不需要新 client |
| 新增一個內建處理模式 | `Type4Me/UI/AppState.swift` | 仿照 `formalWriting`，注意穩定 UUID |
| 修改語音潤色 Prompt | `Type4Me/UI/AppState.swift` | `formalWritingPromptTemplate` 字串 |
| 修改 ASR 音訊參數 | `Type4Me/Audio/AudioCaptureEngine.swift` | `sampleRate`, `chunkDurationMs` |
| 修改熱鍵行為 | `Type4Me/Input/HotkeyManager.swift` | hold/toggle 邏輯 |
| 修改文字注入方式 | `Type4Me/Injection/TextInjectionEngine.swift` | `inject()` 方法 |
| 修改 ASR 識別後處理 | `Type4Me/Session/RecognitionSession.swift` | `stopRecording()` 中的 pipeline |
| 新增設定選項 | `Type4Me/UI/Settings/*.swift` | 對應 Tab |
| 修改 Qwen3-ASR 伺服器邏輯 | `qwen3-asr-server/server.py` | FastAPI WebSocket handler |
| 新增熱詞預設清單 | `Type4Me/Services/HotwordStorage.swift` | `defaultHotwords` 陣列 |
| 修改憑證儲存邏輯 | `Type4Me/Services/KeychainService.swift` | 注意 Keychain partition list |
| 修改 SQLite schema | `Type4Me/Database/HistoryStore.swift` | `init()` 中的 CREATE TABLE + ALTER |
| 修改部署流程 | `scripts/deploy.sh`, `scripts/package-app.sh` | 注意 CDHash 更新邏輯 |
| 修改音效 | `Type4Me/Session/SoundFeedback.swift` + `Resources/Sounds/` | WAV 文件 + enum |
| 修改 Mermaid/浮動條 UI | `Type4Me/UI/FloatingBar/FloatingBarView.swift` | SwiftUI view |

---

## 模組依賴關係圖

```mermaid
graph TB
    subgraph UI["UI Layer (@MainActor)"]
        AppState["AppState<br/>(FloatingBarPhase, availableModes)"]
        FloatingBar["FloatingBarPanel<br/>(NSPanel)"]
        Settings["SettingsView<br/>(TabView)"]
    end

    subgraph Core["Core Layer (actor)"]
        Session["RecognitionSession<br/>(state machine)"]
        Audio["AudioCaptureEngine<br/>(AVCaptureSession)"]
        Injection["TextInjectionEngine<br/>(NSPasteboard + Cmd+V)"]
        History["HistoryStore<br/>(SQLite actor)"]
    end

    subgraph ASR["ASR Plugin Layer"]
        Registry["ASRProviderRegistry<br/>(factory)"]
        VolcClient["VolcASRClient"]
        DeepgramClient["DeepgramASRClient"]
        OtherASR["...其他 8 個客戶端"]
    end

    subgraph LLM["LLM Layer"]
        LLMReg["LLMProviderRegistry"]
        DoubaoClient["DoubaoChatClient<br/>(10 廠商共用)"]
        ClaudeClient["ClaudeChatClient"]
    end

    subgraph Services["Services"]
        Keychain["KeychainService<br/>(Keychain + JSON)"]
        Hotword["HotwordStorage<br/>(JSON)"]
        Snippet["SnippetStorage<br/>(JSON)"]
        SVM["SenseVoiceServerManager<br/>(Python process)"]
    end

    subgraph Input["Input"]
        Hotkey["HotkeyManager<br/>(CGEventTap)"]
    end

    subgraph External["外部"]
        CloudASR["雲端 ASR API<br/>(WebSocket/REST)"]
        CloudLLM["雲端 LLM API<br/>(REST)"]
        PythonServer["qwen3-asr-server<br/>(FastAPI WebSocket)"]
    end

    AppDelegate -- "setOnASREvent" --> Session
    Hotkey -- "onStart/onStop" --> AppDelegate
    AppDelegate -- "startRecording/stopRecording" --> Session

    Session --> Audio
    Session --> Registry
    Session --> Injection
    Session --> History
    Session --> LLMReg

    Registry --> VolcClient
    Registry --> DeepgramClient
    Registry --> OtherASR

    VolcClient --> CloudASR
    DeepgramClient --> CloudASR
    OtherASR --> CloudASR
    OtherASR --> PythonServer

    LLMReg --> DoubaoClient
    LLMReg --> ClaudeClient
    DoubaoClient --> CloudLLM
    ClaudeClient --> CloudLLM

    Session --> Keychain
    Session --> Hotword
    Session --> Snippet

    SVM --> PythonServer

    Session -- "onASREvent" --> AppState
    AppState --> FloatingBar
    AppState --> Settings
```
