# AIG Lab Wiki

研究問題：在相同模型、時間與算力下，改進後的工具環境（E1）能否讓 LLM 從高階函數合成出更小、符合深度限制的等價 AIG。完整設計以 repo 內文件為準：

- [研究提案](https://github.com/swear01/aig-lab/blob/main/docs/proposal.md)
- [執行規格與驗收](https://github.com/swear01/aig-lab/blob/main/docs/protocol.md)
- [實驗環境與隔離](https://github.com/swear01/aig-lab/blob/main/docs/environment.md)
- [Agent 規則](https://github.com/swear01/aig-lab/blob/main/AGENTS.md)

Wiki 只放總覽、決策與批次紀錄，細節與規格以 repo 為準。

## 頁面

- [[實驗環境]]：資源設定、核心槽位、GPU 共用、映像
- [[批次紀錄]]：每一輪的設定、結果與是否有效
- [[開發流程]]：誰實作、誰審查、PR 與文件規則

## 目前狀態（2026-12-18）

- 第一輪 E0 開發批次因資源配置錯誤作廢，見 [[批次紀錄]]。
- 正在把批次程式搬進 repo（`harness/`），並改用 Dockerfile 建立可重建的工具映像。
- 第二輪開發批次在每個模型試跑通過、且經確認後才會開跑。
