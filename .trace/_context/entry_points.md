# Entry Points — Type4Me

## 程式啟動點

### @main 入口：`Type4Me/Type4MeApp.swift`

```swift
@main
struct Type4MeApp: App {
    @NSApplicationDelegateAdaptor(AppDelegate.self) var appDelegate
    // ...
}
```

這是 Swift App 的唯一入口。SwiftUI App protocol 控制三個場景：
1. `MenuBarExtra("Type4Me", ...)` — 選單列圖示
2. `Window("settings")` — 設定視窗 (1200x800)
3. `Window("setup")` — 設定精靈視窗

---

## 啟動流程（AppDelegate.applicationDidFinishLaunching）

位置：`Type4Me/Type4MeApp.swift:46-250`

```
applicationDidFinishLaunching
│
├── 1. Dock 圖示設定 (tf_showDockIcon UserDefaults)
├── 2. KeychainService.migrateIfNeeded() — 憑證從 JSON → Keychain 遷移
├── 3. HotwordStorage.migrateIfNeeded() — 熱詞資料結構遷移
├── 4. SnippetStorage.migrateIfNeeded() — 片段資料遷移
├── 5. VolcHotwordSyncManager.syncIfNeeded() — 非同步同步熱詞到火山雲端
├── 6. DebugFileLogger.startSession() — 開始 debug 日誌
├── 7. FloatingBarController 初始化 — 建立懸浮錄音條 NSPanel
├── 8. historyStore.migrateCharacterCounts() — 資料庫欄位遷移 (async)
├── 9. SoundFeedback.warmUp() — 預熱聲音播放器
├── 10. session.warmUp() — 預熱 AVCaptureSession
├── 11. session.setOnAudioLevel() — 連接音量視覺化回調
├── 12. session.setOnASREvent() — 連接 ASR 事件 → AppState 橋接
│    ├── .ready → AppState.markRecordingReady() + 播放開始音
│    ├── .transcript → AppState.setLiveTranscript()
│    ├── .completed → AppState.stopRecording()
│    ├── .processingResult → AppState.showProcessingResult()
│    ├── .finalized → AppState.finalize()
│    └── .error → AppState.showError()
├── 13. UpdateChecker.startPeriodicChecking() — 版本更新
├── 14. refreshModeAvailability() — 與當前 ASR Provider 協調可用模式
├── 15. NotificationCenter 觀察者 (modesDidChange, asrProviderDidChange, 等)
├── 16. startHotkeyWithRetry() — CGEventTap 全域熱鍵 (需 Accessibility 權限)
├── 17. 首次啟動 → 顯示設定精靈
└── 18. 本地 ASR 啟動 (如選擇 .sherpa):
     ├── 若 Qwen3 已內嵌 → SenseVoiceServerManager.shared.start()
     └── 若 cloud build → 切換到 .volcano
```

---

## 核心依賴物件（AppDelegate 持有）

| 物件 | 類型 | 用途 |
|------|------|------|
| `appState` | `AppState` | UI 狀態 (@Observable，@MainActor) |
| `appUpdater` | `AppUpdater` | 版本更新狀態 |
| `floatingBarController` | `FloatingBarController` | 懸浮錄音條 NSPanel |
| `hotkeyManager` | `HotkeyManager` | CGEventTap 全域熱鍵 |
| `session` | `RecognitionSession` | 核心 Actor：錄音→ASR→注入 |

---

## 熱鍵觸發流程

`HotkeyManager` 捕獲全域按鍵事件後呼叫：

```
onStart callback (ModeBinding)
├── 安全檢查：若已在錄音 → 重定向到 stop
├── 解析 effectiveMode (考慮 ASR provider 限制)
├── AppState.currentMode = effectiveMode
├── AppState.startRecording()  ← UI 立即顯示
└── session.startRecording(mode:) ← 非同步，實際啟動

onStop callback (ModeBinding)
├── AppState.stopRecording()
└── session.stopRecording()
```

特殊熱鍵：
- **ESC**：`onESCAbort` → `session.abortInjection()` + `session.stopRecording()`
- **Cross-mode stop**：`onCrossModeStop` → `session.switchMode()` + `session.stopRecording()`

---

## URL Scheme 處理

`type4me://reload-vocabulary` → `SenseVoiceServerManager.syncHotwordsAndRestart()`  
主要供配套 Skill（Claude Code）呼叫以更新熱詞

---

## 初始化優先順序重點

1. **凭证遷移早於一切** — `migrateIfNeeded()` 在最前面
2. **音訊預熱** — `warmUp()` 減少第一次錄音的感知延遲
3. **熱鍵重試** — Accessibility 權限未授予時，每 2 秒重試，最多 5 次
4. **本地 ASR 最後啟動** — Python 伺服器啟動在所有 UI 初始化之後
