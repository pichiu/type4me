# Type4Me — 專案總覽與速查

## 一句話摘要

Type4Me 是一款 macOS 選單列語音輸入工具，透過全域熱鍵錄音、本地或雲端 ASR 轉文字，可選配 LLM 進行潤色/翻譯/Prompt 優化後，自動貼入任意應用程式的游標位置。

---

## 技術棧總覽

| 類別 | 技術 | 版本 | 用途 |
|------|------|------|------|
| 語言 | Swift | 5 (tools 6.2) | 主應用程式 |
| 平台 | macOS | 14.0+ Sonoma | 執行環境 |
| 建置工具 | Swift Package Manager | - | 無 Xcode project 檔案 |
| UI 框架 | SwiftUI | - | MenuBarExtra + 設定視窗 |
| 音訊 | AVFoundation (AVCaptureSession) | - | 16kHz mono PCM16-LE |
| 本地 ASR | SenseVoice (sherpa-onnx) | 可選 | 串流識別，需 xcframework |
| 本地 ASR 校準 | Qwen3-ASR (Python/MLX) | - | 高精度最終校準，Apple Silicon |
| Python 框架 | FastAPI + uvicorn | - | Qwen3-ASR WebSocket 服務 |
| 資料庫 | SQLite3 | - | 識別歷史記錄 |
| 憑證儲存 | macOS Keychain + JSON | - | 混合儲存 (安全/非安全分離) |
| 全域熱鍵 | CGEventTap | - | 需 Accessibility 權限 |
| 文字注入 | NSPasteboard + Cmd+V | - | 貼入任意應用 |

**ASR 廠商**（已實作 client）：SenseVoice、Apple Speech、Volcano/豆包、Deepgram、AssemblyAI、ElevenLabs、Soniox、百炼、百度、OpenAI（批次）

**LLM 廠商**（12 個）：豆包、MiniMax、百炼、Kimi、OpenRouter、OpenAI、Gemini、DeepSeek、智谱、Claude、Ollama

---

## 關鍵指令速查

```bash
# 環境準備
xcode-select --install          # Xcode Command Line Tools (必要)
brew install python@3.12        # Python (用於 Qwen3-ASR，可選)
brew install cmake              # CMake (用於 sherpa-onnx，可選)

# 可選：建置 sherpa-onnx 標點恢復引擎（~5 分鐘）
bash scripts/build-sherpa.sh

# 可選：設定 Qwen3-ASR Python 服務（Apple Silicon only）
cd qwen3-asr-server && python3.12 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt && cd ..

# 編譯
swift build -c release

# 完整部署（編譯 + 打包 + 簽名 + 安裝 + 啟動）
bash scripts/deploy.sh

# 後續更新
git pull && bash scripts/deploy.sh
```

---

## 文件地圖

| 文件 | 內容 |
|------|------|
| [INDEX.md](INDEX.md) | 本文件：總覽與速查 |
| [CODEBASE_MAP.md](CODEBASE_MAP.md) | 程式碼地圖與「我想改 X 看哪裡」速查 |
| [ARCHITECTURE.md](ARCHITECTURE.md) | 系統架構、元件、資料流、設計決策 |
| [DATA_MODEL.md](DATA_MODEL.md) | 資料模型、SQLite schema、狀態管理 |
| [API_SURFACE.md](API_SURFACE.md) | ASR/LLM Provider API、設定協議 |
| [DEV_GUIDE.md](DEV_GUIDE.md) | 環境建置、開發 workflow、除錯技巧 |
| [DISCOVERY_LOG.md](DISCOVERY_LOG.md) | 探索紀錄、文件落差、技術債 |

---

## 專案專屬術語表

| 術語 | 說明 |
|------|------|
| **ASR** | Automatic Speech Recognition，語音識別 |
| **Provider** | 實作 `ASRProviderConfig` + `SpeechRecognizer` 的廠商插件 |
| **RecognitionSession** | Swift actor，核心狀態機（錄音→ASR→LLM→注入） |
| **AppState** | @Observable UI 狀態，`barPhase` 控制懸浮條顯示 |
| **FloatingBar** | 懸浮錄音條 NSPanel，顯示即時字幕 |
| **ProcessingMode** | 處理模式（快速/潤色/翻譯/自定義），含 hotkey 綁定和 prompt |
| **Speculative LLM** | 錄音中預先觸發 LLM，若最終文字吻合則重用結果（減少延遲）|
| **Batch Fallback** | 串流 ASR 失敗時改用完整音訊批次請求的回退機制 |
| **Session Generation** | 整數計數器，防止舊 session 的殭屍 Task 污染新 session |
| **SenseVoice** | Alibaba 的多語言本地 ASR 模型（串流）|
| **Qwen3-ASR** | Alibaba 的高精度 ASR 模型（校準，Apple Silicon + MLX）|
| **CredentialField** | 描述廠商憑證欄位的 struct，動態渲染設定 UI |
| **Hotword** | 提升特定詞彙識別率的熱詞（如 `Claude`、`Kubernetes`）|
| **Snippet** | 片段替換規則（如「我的郵箱」→ 實際郵箱）|
| **Boosting Table** | 火山引擎的雲端熱詞表，比 inline hotwords 效果更好 |
| **CGEventTap** | macOS 系統級事件攔截機制，用於全域熱鍵 |
| **Hold/Toggle style** | 熱鍵模式：按住說話 vs 按一下開始再按停止 |
| **Injection** | 文字注入：透過剪貼板 Cmd+V 貼入目標應用 |
| **barPhase** | `FloatingBarPhase` enum：hidden/preparing/recording/processing/done/error |
| **Cloud build** | 不含 sherpa-onnx 的版本（~4MB DMG）|
| **Local build** | 含 SenseVoice + Qwen3-ASR 的版本（~725MB DMG）|
