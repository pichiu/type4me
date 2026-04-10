# Stage 1 偵察報告 — Type4Me

## 一句話摘要

Type4Me 是一款 macOS 選單列語音輸入工具，提供本地雙引擎（SenseVoice 串流 + Qwen3-ASR 校準）與 8 家雲端 ASR 廠商支援，並可透過 LLM 對識別結果進行潤色、翻譯、Prompt 優化等後處理。

---

## 技術棧

| 類別 | 技術 | 版本/備註 |
|------|------|---------|
| 語言 | Swift | Swift 6.2 tools, Swift 5 mode |
| 平台 | macOS | 14.0+ (Sonoma) |
| 建置 | Swift Package Manager | 無 Xcode project 檔案 |
| UI | SwiftUI | MenuBarExtra + Window |
| 本地 ASR | SenseVoice (sherpa-onnx) | 串流，可選 xcframework |
| 本地 ASR 校準 | Qwen3-ASR (Python) | MLX/Metal, Apple Silicon only |
| Python 執行環境 | Python 3.12 | 管理 qwen3-asr-server |
| Python 框架 | FastAPI + uvicorn | WebSocket server |
| 音訊 | AVFoundation (AVCaptureSession) | 16kHz mono PCM16-LE |
| 資料庫 | SQLite3 (直接 C API) | history.db |
| 憑證儲存 | macOS Keychain + JSON | 混合儲存 |
| 選單列 | SwiftUI MenuBarExtra | macOS 13+ |
| 全域熱鍵 | CGEventTap | Accessibility 權限 |
| 文字注入 | NSPasteboard + Cmd+V | 剪貼板式注入 |
| 可選 | sherpa-onnx.xcframework | 標點恢復，需本地 cmake 編譯 |
| CI/CD | GitHub Actions | `.github/workflows/update-homebrew.yml` |

---

## 目錄結構（3 層）

```
type4me/
├── Type4Me/                    # 主 Swift 原始碼
│   ├── Type4MeApp.swift        # @main 入口 + AppDelegate + MenuBarContent
│   ├── ASR/                    # ASR 抽象層與各廠商實作
│   │   ├── ASRProvider.swift   # Provider enum + CredentialField + 協議
│   │   ├── ASRProviderRegistry.swift  # Plugin registry + capabilities
│   │   ├── SpeechRecognizer.swift     # Protocol + RecognitionEvent + LLMConfig
│   │   ├── Providers/          # 每廠商 Config (17 個)
│   │   ├── SenseVoiceWSClient.swift   # 本地雙引擎 WebSocket 客戶端
│   │   ├── SenseVoiceASRClient.swift  # sherpa-onnx 原生串流客戶端
│   │   ├── VolcASRClient.swift        # 火山引擎 (串流)
│   │   ├── DeepgramASRClient.swift    # Deepgram (串流)
│   │   ├── AssemblyAIASRClient.swift  # AssemblyAI (串流)
│   │   ├── ElevenLabsASRClient.swift  # ElevenLabs Scribe v2 (串流)
│   │   ├── SonioxASRClient.swift      # Soniox (串流)
│   │   ├── BailianASRClient.swift     # 百炼 (串流)
│   │   ├── BaiduASRClient.swift       # 百度 (串流)
│   │   ├── OpenAIASRClient.swift      # OpenAI (批次 REST)
│   │   ├── AppleASRClient.swift       # Apple Speech (串流, PCMBuffer)
│   │   └── SherpaPunctuationProcessor.swift # CT-Transformer 標點 (可選)
│   ├── Audio/                  # 音訊擷取
│   │   ├── AudioCaptureEngine.swift   # AVCaptureSession, 16kHz PCM16-LE
│   │   └── AudioChunkBuffer.swift     # 音訊分塊緩衝
│   ├── Session/                # 核心狀態機
│   │   ├── RecognitionSession.swift   # Actor: 錄音→ASR→LLM→注入
│   │   └── SoundFeedback.swift        # 聲音回饋 (開始/停止/錯誤)
│   ├── UI/                     # SwiftUI 介面
│   │   ├── AppState.swift             # @Observable 狀態 + ProcessingMode
│   │   ├── FloatingBar/        # 懸浮錄音條
│   │   ├── Settings/           # 設定頁面 (ASR/LLM/模式/詞庫/歷史)
│   │   ├── Setup/              # 設定精靈
│   │   └── DesignSystem.swift  # TF 設計系統 (顏色/間距)
│   ├── LLM/                    # LLM 客戶端
│   │   ├── LLMProvider.swift          # 12 個 LLM 廠商 enum
│   │   ├── LLMProviderRegistry.swift  # LLM registry
│   │   ├── LLMClient.swift            # Protocol
│   │   ├── DoubaoChatClient.swift     # OpenAI-compatible client (多廠商共用)
│   │   ├── ClaudeChatClient.swift     # Anthropic API client
│   │   ├── ASRVariantGenerator.swift  # 熱詞候選生成
│   │   └── PromptContext.swift        # {selected}/{clipboard} 擷取
│   ├── Input/
│   │   └── HotkeyManager.swift        # CGEventTap 全域熱鍵
│   ├── Injection/
│   │   └── TextInjectionEngine.swift  # 剪貼板注入 + 恢復
│   ├── Database/
│   │   └── HistoryStore.swift         # SQLite 歷史記錄 (actor)
│   ├── Services/               # 後台服務
│   │   ├── SenseVoiceServerManager.swift  # Python 伺服器生命週期
│   │   ├── ModelManager.swift          # 模型下載/管理
│   │   ├── KeychainService.swift       # 憑證讀寫
│   │   ├── HotwordStorage.swift        # 熱詞儲存
│   │   ├── SnippetStorage.swift        # 片段替換儲存
│   │   ├── ModeStorage.swift           # 處理模式持久化
│   │   ├── VolcHotwordSyncManager.swift # 火山雲端熱詞同步
│   │   ├── UpdateChecker.swift         # 版本更新檢查
│   │   └── DebugFileLogger.swift       # Debug 日誌
│   ├── Protocol/               # 廠商 WebSocket 協議實作
│   │   ├── VolcProtocol.swift / VolcHeader.swift
│   │   ├── DeepgramProtocol.swift
│   │   ├── AssemblyAIProtocol.swift
│   │   ├── BailianProtocol.swift
│   │   ├── BaiduProtocol.swift
│   │   ├── ElevenLabsProtocol.swift
│   │   └── SonioxProtocol.swift
│   ├── Bridge/
│   │   └── SherpaOnnxBridge.swift     # C API Swift 橋接 (條件編譯)
│   └── Permissions/
│       └── PermissionManager.swift    # 麥克風/輔助功能權限
├── Type4MeTests/               # 測試 (XCTest)
├── qwen3-asr-server/           # Python Qwen3-ASR 服務
│   ├── server.py               # FastAPI WebSocket 伺服器
│   └── requirements.txt        # mlx-qwen3-asr, fastapi, uvicorn 等
├── sensevoice-server/          # (舊版 Python SenseVoice 伺服器，已棄用)
├── AECTest/                    # 回聲消除實驗 (SpeexDSP, 獨立 SPM 套件)
├── DoubaoHook/                 # Doubao App hook 工具 (Objective-C)
├── scripts/
│   ├── deploy.sh               # 編譯 + 打包 + 簽名 + 安裝 + 啟動
│   ├── package-app.sh          # .app bundle 封裝邏輯
│   └── build-sherpa.sh         # 編譯 sherpa-onnx.xcframework (可選)
├── docs/                       # 文件與計劃
│   ├── plans/                  # 開發計劃文件
│   └── vocabulary-draft.md     # 熱詞草稿
├── Package.swift               # SPM 設定，條件式 sherpa 依賴
├── CLAUDE.md                   # 開發指南 (AI 友好)
├── CHANGELOG.md                # 版本變更記錄
└── CODE_REVIEW_2026-03-30.md   # 程式碼審查記錄
```

---

## 架構模式

**Monolith with Plugin Architecture**

- 單一可執行檔 (macOS app bundle)
- ASR 引擎為可插拔 Plugin：`ASRProvider` enum → `ASRProviderConfig` protocol → `ASRProviderRegistry` 工廠
- LLM 廠商同樣為可插拔：`LLMProvider` enum → `LLMProviderRegistry`
- Python Qwen3-ASR 伺服器作為 sidecar process，透過 WebSocket 與主進程通訊

---

## 既有文件摘要

### CLAUDE.md（最主要文件）
詳細說明架構、建置流程、關鍵檔案對照、開發模式與已知 pattern。此文件是 AI 友好的設計指南。

### README.md
面向終端用戶與 AI Agent。包含功能介紹、下載連結、建置步驟、架構概覽表。

### CHANGELOG.md
版本記錄，從 v1.6.1 到 v1.8.1（最新）。反映快速迭代的開發節奏。

### docs/2026-04-03-community-pr-merge.md
社群 PR 合併記錄，記錄了 5 個 PR（#99-#103）的合入決策與改造細節。

---

## 文件落差分析

| 文件描述 | 程式碼實際狀況 | 位置 |
|----------|--------------|------|
| CLAUDE.md 說 ASRProvider 有 15 cases | 實際程式碼有 17 cases (含 apple, elevenlabs) | `ASRProvider.swift:1-45` |
| CLAUDE.md 說「已實現 8 家」| Registry 實際有 10 家有 createClient (含 apple, soniox) | `ASRProviderRegistry.swift:30-110` |
| README 說「LLM 13 個 provider」| 程式碼 LLMProvider enum 有 12 個 (ollama 是其中之一) | `LLMProvider.swift:1-20` |
| sensevoice-server/ 目錄存在 | CLAUDE.md 說 SenseVoice 現在是原生 sherpa-onnx，Python 伺服器已棄用 | ⚠️ 待確認實際使用狀況 |

---

## 已知技術債 / TODO

來自 CHANGELOG 與程式碼：
- `SonioxAsyncClient.swift` 保留但部分功能被刪除（batch fallback 仍在用）
- `sensevoice-server/` 目錄可能已成死碼（⚠️ 未驗證）
- `AECTest/` 是獨立的 SpeexDSP 回聲消除實驗，未整合進主應用
- Apple Developer 簽名憑證尚未申請（README 有說明）
