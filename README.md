# VAE 混合式代理工程｜AI Agent 雲地協作與獨立驗收

**ai-to-agent-vae-hybrid** 用一份每日晨報示範如何讓 Muse 撰稿、Antigravity 搭配 Gemini 逐條查證，最後由陳董核准。

> 雲端常駐，地端審查；交接有據，驗收在人。

## 一份有來源的晨報，為什麼還要審？

「支援雲端排程」和「免費帳號也能用雲端排程」只差幾個字，卻會改變採購決策。審查者要指出原文支持哪一句、缺了什麼條件，讓主管能直接判斷。

這套 VAE（Visual Agent Engineering）方法適合處理公開情報與教學案例。首輪以人工傳遞副本，禁止接入正式環境、會員或健康資料。此版本提供操作文件，不含自動化程式。

## VAE 系列專案

| Repository | 核心定位 | 解決問題 |
|---|---|---|
| [ai-to-agent-vae](https://github.com/draiagent/ai-to-agent-vae) | VAE 核心方法論 | 如何設計 Agent 工程？ |
| [ai-to-agent-vae-framework](https://github.com/draiagent/ai-to-agent-vae-framework) | VAE 通用工程框架 | 如何建立完整工程架構？ |
| [ai-to-agent-vae-hybrid](https://github.com/draiagent/ai-to-agent-vae-hybrid) | VAE 混合式協作工程 | 如何實現雲地互補與資源配置？ |
| [ai-to-agent-osd](https://github.com/draiagent/ai-to-agent-osd) | 多 Agent 協作決策模型 | 如何選擇協作模式？ |
| [ai-to-agent-re-agent](https://github.com/draiagent/ai-to-agent-re-agent) | 工作流程拆解與重組 | 如何優化現有工作流程？ |
| [ai-to-agent-output-review](https://github.com/draiagent/ai-to-agent-output-review) | 獨立驗收與品質管理 | 如何確保交付成果符合需求？ |
| [ai-to-agent-vae-playbook](https://github.com/draiagent/ai-to-agent-vae-playbook) | VAE 專案啟動手冊 | 如何啟動專案，並把經驗留給下次？ |

本專案以每日晨報示範雲地分工與寫審交接。第一次試跑只需本專案的檔案，無須下載其他五個專案。

## 第一次試跑

準備能上網查證的隔離審查環境與兩個獨立工作階段，無須安裝本專案。若無法隔離私人檔案，先用人工比對範例。

1. 將 [共同規則](AGENTS.md)、[VAC-01](tasks/VAC-01.md) 及主題交給 Muse。例如「查清楚 Antigravity 雲端排程有哪些方案限制」。
2. 人工檢查交付清單，僅將晨報、清單、規則副本和 [VAC-02](tasks/VAC-02.md) 交給審查者。保留原稿，不交出撰稿對話或答案。
3. 取得逐條審查表。一般錯誤退回 Muse，修訂後重審，最多退回兩次。審查通過再由陳董核准指定版本。
4. 可先用 [測試晨報](examples/report.md) 和 [交付清單](examples/manifest.json) 代替第一步。預期會退回一條錯誤主張，完成後才開啟 [對照答案](examples/answer.md)。

## 三張工程圖卡

### 01　VAE 雲地協作

![分派、過關、優選](assets/01.png)

### 02　VAC-01 每日晨報生成

![Muse 撰稿與交付](assets/02.png)

### 03　VAC-02 晨報獨立審查

![Antigravity 與 Gemini 逐條查證](assets/03.png)

## 文件與版本

- [分工與決策](docs/architecture.md) 說明 VAD、任務權限及後續規劃。
- [三輪小規模實測結果](docs/results-2026-12-23.md) 記錄失敗、修正與限制。
- [驗收紀錄表](docs/trial.md) 供人工記錄實際結果。
- [發布說明與 GitHub 設定](RELEASE.md) · [更新紀錄](CHANGELOG.md) · [貢獻方式](CONTRIBUTING.md)

專案 v0.2.0 · 2026-12-23｜採用架構草案 v0.3。已完成三輪小規模實測，以人工傳遞檔案。Drive 自動交接、排程與 Obsidian 拆卡尚未測試。圖卡為 v0.1 定稿，任務細節以文字版為準。

## 授權與作者

[保留所有權利](LICENSE)。三張圖卡取自作者提供的定稿包，品牌、肖像與第三方素材不另授權。

AI Coach 益力康陳董 x CGM Coach 血糖教練 | 2026 AI to Agent | 2027 AI to AGI Agent
