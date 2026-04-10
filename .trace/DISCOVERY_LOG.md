# DISCOVERY_LOG.md — Type4Me 探索紀錄與待解問題

> 產生日期：2026-04-10  
> 資料來源：`.trace/_context/` 所有 context 檔案 + 程式碼直接搜尋

---

## 1. 文件落差清單

以下為文件描述與實際程式碼的已確認差異。

| # | 文件描述 | 程式碼實際狀況 | 位置 |
|---|----------|--------------|------|
| 1 | CLAUDE.md 說「ASRProvider enum: 15 cases」 | 實際有 **17 cases**（sherpa, apple, openai, azure, google, aws, deepgram, assemblyai, elevenlabs, soniox, volcano, aliyun, bailian, tencent, baidu, iflytek, custom） | `Type4Me/ASR/ASRProvider.swift:7-26` |
| 2 | CLAUDE.md 說「已實現 8 家 cloud ASR provider」 | Registry 實際有 **10 家**有 `createClient`（apple, volcano, deepgram, assemblyai, elevenlabs, soniox, bailian, baidu, openai，加上條件編譯的 sherpa） | `Type4Me/ASR/ASRProviderRegistry.swift:53-113` |
| 3 | CLAUDE.md / recon.md 說「LLM 13 個 provider」 | `LLMProvider.swift` 實際只有 **12 個** cases（doubao, minimaxCN, minimaxIntl, bailian, kimi, openrouter, openai, gemini, deepseek, zhipu, claude, ollama）。recon.md 也記錄 12 個 | `Type4Me/LLM/LLMProvider.swift:6-17` |
| 4 | CLAUDE.md 說「Providers/ 目錄」只提到各廠商 Config 但未明確列出 apple | `AppleASRConfig.swift` 確實存在，Apple Speech 是完整實作的 provider | `Type4Me/ASR/Providers/AppleASRConfig.swift` |
| 5 | README「LLM 12 個 provider + local Qwen offline」 | Local Qwen offline 屬於 ollama case，並非獨立 provider case | `Type4Me/LLM/LLMProvider.swift` |
| 6 | CLAUDE.md「SenseVoiceServerManager 管理 Qwen3-ASR Python 伺服器」 | `LocalServerCoordinator.swift` 是新增的 wrapper（未在 CLAUDE.md 中提及），負責 UI 層狀態橋接 | `Type4Me/Services/LocalServerCoordinator.swift` |
| 7 | CLAUDE.md 說「ASRCustomizationStorage」不存在 | 實際檔案為 `ASRCustomizationStorage.swift`，存放 `ASRBiasSettings`（boostingTableID + contextHistoryLength） | `Type4Me/Services/ASRCustomizationStorage.swift` |

---

## 2. 程式碼中的 TODO / FIXME / HACK

使用 `grep -rn "TODO\|FIXME\|HACK\|WORKAROUND" Type4Me/ --include="*.swift"` 搜尋結果：

**結果：無任何 TODO、FIXME、HACK、WORKAROUND 標記。**

搜尋到的僅有：
- `Type4Me/ASR/SenseVoiceASRClient.swift:187` — `⚠️` 用於 smoke test 異常日誌（runtime log，非開發標記）
- `Type4Me/UI/Settings/ModesSettingsTab.swift:527-528` — `⚠️` 用於 UI 警告文字（面向使用者的提示）

結論：此專案沒有遺留的開發待辦標記，技術債以隱性方式存在（詳見第 3 節）。

---

## 3. 已知技術債清單

| 類別 | 描述 | 影響範圍 |
|------|------|---------|
| 廢棄目錄殘留 | `sensevoice-server/` 目錄仍保留在 repo 中，主要 Swift 程式碼已不引用它（詳見第 5 節） | 新進開發者混淆，佔用 repo 空間 |
| 批次回退無重試 | 串流 ASR 失敗後觸發 batch fallback，但若 batch 也失敗，直接報錯不重試 | `RecognitionSession.swift:523-536`；使用者體驗 |
| 無 circuit breaker | 每次 ASR 連線失敗都直接拋錯，沒有熔斷機制防止在服務中斷時持續嘗試 | `Type4Me/ASR/` 所有 client 檔案 |
| 注入方式單一 | `TextInjectionEngine` 只有 Cmd+V 剪貼板注入，AX API 直接寫入未實作（部分 app 不支援 Cmd+V 模擬） | `Type4Me/Injection/TextInjectionEngine.swift` |
| 本地化方案非標準 | 使用自訂 `L()` 函式取代 `NSLocalizedString`，無法利用 Xcode 標準 l10n 工具鏈 | `Type4Me/UI/Localization.swift` |
| Apple Developer 憑證未申請 | 目前無程式碼簽名憑證，無法上架 Mac App Store，分發受限 | `scripts/deploy.sh` |
| `AppUpdater.swift` 未完整 trace | 版本更新下載與安裝邏輯未在 context 檔案中深入調查 | `Type4Me/Services/AppUpdater.swift` |
| `SonioxAsyncClient` 為 batch fallback 特例 | Soniox 同時有串流 client 和 async batch client，batch fallback 邏輯散落在 `RecognitionSession` 中 | `RecognitionSession.swift:1006-1083` |

---

## 4. 未解答的疑問或模糊地帶

| # | 疑問 | 狀態 |
|---|------|------|
| ⚠️ 1 | `sensevoice-server/` 是否已完全廢棄，或仍有某些建置腳本在 CI/CD 中引用它？`build-sensevoice-server.sh` 明確引用此目錄 | 未驗證完整廢棄狀態 |
| ⚠️ 2 | `AECTest/` 的回聲消除 (SpeexDSP) 實驗是否有計劃整合進主應用？目前為完全獨立套件 | 未有整合計劃文件 |
| ⚠️ 3 | `DoubaoHook/` 是否仍在積極使用中？`TEST_LEVEL 6` 顯示已為「完整 snippet 處理」狀態，但未確認當前開發需求 | 未驗證使用狀態 |
| ⚠️ 4 | `LocalServerCoordinator` 與 `SenseVoiceServerManager` 的職責邊界為何？前者是 wrapper 還是替代品？ | 需確認是否有重複邏輯 |
| ⚠️ 5 | Apple Speech provider 的 `.pcmBuffer` 音訊格式路徑與 `AVCaptureSession` 輸出的 PCM Data 路徑是如何整合的？`RecognitionSession` 如何決定呼叫 `sendAudio()` 或 `sendAudioBuffer()`？ | 未深入 trace |
| ⚠️ 6 | `SystemVolumeManager`（在 data_flow 中提到錄音時降低系統音量）是否有恢復失敗的邊緣案例（如 app crash 時）？ | 未驗證 crash recovery |
| ⚠️ 7 | `UpdateChecker` 讀取的 `updates.json` 位於何處（GitHub URL）？`AppUpdater` 的安裝邏輯是否有 rollback 機制？ | 未深入調查 |
| ⚠️ 8 | `VolcBoostingTableManager` 的雲端熱詞同步是否有速率限制或配額上限處理？ | 未驗證 |
| ⚠️ 9 | `tf_language` UserDefaults 預設值描述為「system」，但程式碼如何對應系統語言到 zh/en 兩個選項？ | 未驗證 |

---

## 5. sensevoice-server/ 目錄狀態

### 目錄內容

```
sensevoice-server/
├── requirements.txt
├── sensevoice-server.spec      # PyInstaller 打包規格
├── sensevoice_model.py         # SenseVoice 模型封裝
├── server.py                   # FastAPI WebSocket 伺服器（原版 SenseVoice Python 伺服器）
├── test_audio.npy
└── test_audio.wav
```

### 狀態判斷：**實際上已廢棄，但腳本仍保留引用**

| 面向 | 狀態 |
|------|------|
| 主 Swift 程式碼引用 | 無（`SenseVoiceServerManager` 僅管理 `qwen3-asr-server/`） |
| `scripts/build-sensevoice-server.sh` | 仍引用此目錄，用於打包舊版伺服器 |
| `scripts/benchmark_*.py` | 引用 `sensevoice-server/models/` 路徑（LLM benchmark 腳本） |
| `docs/plans/2026-04-01-native-sensevoice-plan.md` | 明確提到「Remove sensevoice-server 相關邏輯」 | 
| `qwen3-asr-server/` | 現行使用中，替代 sensevoice-server |

**結論**：`sensevoice-server/` 在主應用中已棄用。被 native sherpa-onnx（`SenseVoiceASRClient`）+ `qwen3-asr-server/` 取代。但 `scripts/build-sensevoice-server.sh` 尚未清除，benchmark scripts 仍依賴其 models 子目錄。⚠️ 建議確認是否可安全刪除或封存。

---

## 6. AECTest/ 的目的與整合狀態

### 目的

`AECTest/` 是一個**獨立的 Swift Package**，用於驗證 SpeexDSP 回聲消除（Acoustic Echo Cancellation, AEC）效果。

```
AECTest/Sources/AECTest/main.swift 說明：
- 錄製 8 秒音訊（麥克風輸入 + 系統音訊參考 + AEC 輸出）
- 使用 SpeexDSP 的 speex_echo_cancellation()
- 輸出三個 WAV 至 /tmp/（aec-mic.wav, aec-ref.wav, aec-out.wav）
- 依賴：AVFoundation + ScreenCaptureKit + CSpeexDSP
- 用法：swift run（在 AECTest/ 目錄）
```

### 整合狀態

| 面向 | 狀態 |
|------|------|
| 是否整合進主應用 | **否**，完全獨立 |
| 是否有整合計劃 | 無文件記錄 |
| Package.swift 是否引用 | 無（主 Package.swift 不含 AECTest） |
| 實際使用場景 | 開發者手動測試 AEC 效果的實驗工具 |

⚠️ 目前主應用的 `AudioCaptureEngine` 使用 `AVCaptureSession`，不含任何 AEC 處理。若需整合 AEC 以改善麥克風拾取系統聲音的干擾問題，`AECTest/` 的實驗程式碼可作為參考基礎，但需要較大幅度的 audio pipeline 改造。

---

## 7. DoubaoHook/ 的目的

### 定義

`DoubaoHook/` 是一個 **Objective-C 動態連結庫（dylib）注入工具**，用於攔截豆包 IME（DoubaoIme.app）的輸出文字。

### 功能說明

```
DoubaoHook.m — 使用 Obj-C runtime method swizzling，攔截 DoubaoIme 的文字輸出方法
inject.sh    — 編譯 .dylib + 注入 DoubaoIme.app 二進位檔（保留 entitlements）
restore.sh   — 還原原始 DoubaoIme 二進位檔
```

`DoubaoHook.m` 內的 `TEST_LEVEL` 常數（當前值：6）控制攔截行為：
- Level 0-5：漸進式診斷測試
- Level 6：完整 snippet 替換處理（寫入 `doubao-hook.log`）

### 整合狀態

| 面向 | 狀態 |
|------|------|
| 是否整合進主應用 | **否**，完全獨立 |
| 主 Swift 程式碼引用 | 無 |
| 使用對象 | 開發者手動調試豆包 IME 整合問題 |
| 用途推測 | 研究豆包 IME 的 Swift 文字傳遞機制，可能為了實作更深層的 IME 整合，或偵錯 snippet 替換在豆包 IME 中的行為 |

⚠️ 此工具需要手動執行 `inject.sh` 並可能需要 SIP 關閉或特殊簽名。其目的（IME 深度整合 vs 純診斷）需向維護者確認。

---

## 8. 需要更深入調查的區域

| 區域 | 原因 | 建議方式 |
|------|------|---------|
| `AppUpdater.swift` | 版本更新安裝邏輯未 trace，不知是否有 rollback、完整性驗證 | 讀取完整檔案 |
| `AppleASRClient.swift` + PCMBuffer 路徑 | Apple Speech 使用 `.pcmBuffer` 而非 PCM Data，`RecognitionSession` 如何分支處理 | Trace `audioInput` capabilities + `sendAudioBuffer` 呼叫路徑 |
| `HistoryStore.swift` 資料結構 | SQLite schema、欄位遷移邏輯未 trace | 讀取 `HistoryStore.swift` 完整內容 |
| `SystemVolumeManager.swift` | 音量降低與恢復的 CoreAudio 實作，crash 時恢復機制 | 讀取完整檔案 |
| `DebugFileLogger.swift` 日誌脫敏 | v1.7.0+ 只記錄字元數，但確切哪些欄位被脫敏未完整確認 | 讀取完整檔案 |
| Keychain Partition List + CDHash | `deploy.sh` 中的 CDHash 綁定邏輯，更換開發者憑證時的影響 | 讀取 `scripts/deploy.sh` 相關段落 |
| `VolcBoostingTableManager` 速率限制 | 火山雲端 Boosting Table API 同步失敗的處理 | 讀取完整檔案 |

---

## 9. 與維護者確認的問題清單

| # | 問題 | 重要性 |
|---|------|--------|
| 1 | `sensevoice-server/` 目錄是否可以完整刪除？`scripts/build-sensevoice-server.sh` 是否還有用？ | 高（清理 repo） |
| 2 | `DoubaoHook/` 目前的開發狀態是什麼？是正在積極用於調試，還是實驗完成可封存？ | 中 |
| 3 | `AECTest/` 的 SpeexDSP AEC 實驗有沒有計劃整合進主應用的錄音管線？還是只是永久性實驗工具？ | 中 |
| 4 | `LocalServerCoordinator` 和 `SenseVoiceServerManager` 的職責分工是否穩定？前者是否會取代後者的部分功能？ | 中 |
| 5 | CLAUDE.md 的 ASRProvider cases 數量（寫 15）和 LLM provider 數量（寫 13）已過時，是否需要更新文件？ | 低（文件維護） |
| 6 | `ASRBiasSettings`（`ASRCustomizationStorage.swift`）是什麼功能的一部分？目前有沒有 UI 入口可以設定 `contextHistoryLength`？ | 中 |
| 7 | Apple Speech provider 在實際使用場景中是否可用（需要 Apple 伺服器連線，且限特定地區）？是否考慮移除或標注為 experimental？ | 低 |
| 8 | 版本更新（`AppUpdater`）是否有完整性驗證（checksum/簽名驗證）？從 GitHub Releases 下載的 DMG 如何確保安全？ | 高（安全性） |
