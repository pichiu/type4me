# Stage 1 線上搜尋結果

> 本專案為個人開發者（joewongjc）以 Claude Code 建置的 macOS 工具，GitHub repo 為主要資訊來源。
> 以下為相關技術背景資訊（未直接搜尋，依賴既有知識）。

## 相關技術參考

### SenseVoice
- 來源：Alibaba FunAudioLLM
- GitHub: https://github.com/FunAudioLLM/SenseVoice
- 特點：支援 zh/en/yue/ja/ko 多語言，情緒識別，噪音檢測

### streaming-sensevoice
- GitHub: https://github.com/pengzhendong/streaming-sensevoice
- Type4Me 的 SenseVoice 串流架構參考此專案
- 使用 WebSocket 協議，Python 側處理串流

### Qwen3-ASR
- 來源：Alibaba Qwen
- GitHub: https://github.com/QwenLM/Qwen3-ASR
- 特點：基於 MLX 的高精度 ASR 模型，Apple Silicon GPU 加速

### mlx-qwen3-asr
- GitHub: https://github.com/moona3k/mlx-qwen3-asr
- Type4Me 的 Python qwen3-asr-server 使用此庫

### sherpa-onnx
- 來源：k2-fsa
- GitHub: https://github.com/k2-fsa/sherpa-onnx
- 用途：可選的 CT-Transformer 標點恢復（需本地編譯 xcframework）

## 競品分析（來自 README 描述）
- **Typeless**：定位相似的商業語音潤色工具，$30/月，Type4Me 的設計參考
- 主要差異點：Type4Me 開源、可插拔 Provider、自定義 Prompt、歷史記錄可匯出

## 相關社群資源
- 官方詞庫管理 Skill：https://github.com/joewongjc/type4me-vocab-skill
- 配置指引（飛書文件）：https://my.feishu.cn/wiki/QdEnwBMfUi0mN4k3ucMcNYhUnXr

## 版本發布
- 最新版：v1.8.1（2026-04-07）
- GitHub Releases 包含 DMG 下載（cloud 版 ~4MB，local 版 ~725MB）

## 技術說明

### 火山引擎 / 豆包語音
- 中國 ByteDance 旗下語音識別服務
- 支援實時串流 WebSocket
- 提供熱詞（Boosting Table）功能，需要 API Key

### 百炼 / Bailian
- Alibaba Cloud 百炼平台，支援語音識別 + LLM
- 同時作為 ASR provider 和 LLM provider
