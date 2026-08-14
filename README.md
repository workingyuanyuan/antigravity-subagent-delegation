# antigravity-subagent-delegation

本專案解決了 AI 開發過程中讓主代理（調度代理）能夠依據任務形態，將工作委派給 Antigravity 內建 Subagents 的問題。透過本專案的設定，主代理可經由 Antigravity 原生的 `invoke_subagent` 與 `define_subagent` 工具，將有界且可驗證的任務委派出去。主代理負責拆解任務、整合、審查與最終驗收；子代理只負責執行。

## 架構：精簡 GEMINI.md ＋ 一個 Skill

完整的路由與委派策略封裝在 `subagent-delegation-agy` Skill 內，只有在真的要委派時才會載入，因此不會在專案初期的規劃與決策階段佔用主代理的上下文。

留在 `GEMINI.md` 的僅有觸發判斷與「符合條件就載入 Skill」的指示。

## 版本

`versions/agy-subagents-gemini3.7flash/` 是目前的版本目錄。

```text
versions/agy-subagents-gemini3.7flash/
├─ GEMINI.md
├─ docs/
│  └─ routing-policy.md
├─ skills/
│  └─ subagent-delegation-agy/
│     └─ SKILL.md
└─ tests/
   └─ test_scenarios.md
```

## 模型委派範圍 (Tiers)

這套框架不指定特定的底層模型，而是根據任務形態將工作路由到 Antigravity 定義的抽象 tier：

| Tier | `invoke_subagent` 對應 Model | 綁定維度 | 任務形態與路由 |
|---|---|---|---|
| **flash** | `flash` | Coding, Agentic | **預設工作代理。** 實作與重構、Bug 修復、遷移、重複性修改、前端/UI、工作區內多步驟編輯、build-test-fix 迭代、需先探索才能定案的任務、測試撰寫、程式庫研究讀取。 |
| **pro** | `pro` | Reasoning, Math, Language, Instruction, Data | **專家工作代理與升級目標。** 非顯而易見的演算法與量化邏輯；密集規格與多重約束指令；文字即交付物的文案；大型結構化資料轉換/schema 理解。同時是 `flash` 能力不足時的升級目標。 |
| **inherit** | `inherit` | — | 僅用於與主代理上下文緊耦合的工作；不應用於一般的有界委派。 |

> **注意：** `flash_lite` 不適用於本框架處理的任務類型，請勿使用。

## 安裝方式

將配置複製到 Antigravity 全域目錄，所有專案都能共用這套委派策略：

1. 將 `versions/agy-subagents-gemini3.7flash/GEMINI.md` 的內容加入到 `~/.gemini/GEMINI.md` 中。
   * **注意**：如果你的 `~/.gemini/GEMINI.md` 已經有 `# Subagent Delegation` 或類似的委派區塊，請**完全刪除舊區塊**，替換為本專案 `GEMINI.md` 的內容。新的寫法會透過載入 Skill 來取代舊有規則，兩者不能並存。
2. 將 `versions/agy-subagents-gemini3.7flash/skills/subagent-delegation-agy/` 整個資料夾複製到 `~/.gemini/config/skills/` 之下。

最終結構：
```text
~/.gemini/
├─ GEMINI.md                          # 含觸發規則
└─ config/
   └─ skills/
      └─ subagent-delegation-agy/
         └─ SKILL.md                  # 完整委派策略
```

## 前置條件：Git 工作區

本框架依賴 Git 來進行工作區隔離（使用 `share` 與 `branch` 工作區模式）。
**專案必須在 Antigravity 會話開始前就已經是一個 Git 儲存庫（Local Git Checkout）**，否則委派時會發生 `VCS type Unknown` 錯誤，只能退回無隔離的 `inherit` 模式。

## 限制

- **模型選擇：** 你無法指定 `flash` 或 `pro` 背後的具體模型，這由 Antigravity 決定。
- **子代理類型：** 工作者（Worker）絕對不能使用 `self` 類型，否則會繼承全域委派規則導致無限遞迴。讀取類任務可直接使用內建的 `research` 類型。
- **無輪詢：** 委派任務後，主代理不應主動輪詢進度；系統會在子代理透過 `send_message` 回報時主動喚醒主代理。

## 延伸閱讀

- [`versions/agy-subagents-gemini3.7flash/skills/subagent-delegation-agy/SKILL.md`](versions/agy-subagents-gemini3.7flash/skills/subagent-delegation-agy/SKILL.md)：完整編排策略（權威來源，供 Agent 讀取）。
- [`versions/agy-subagents-gemini3.7flash/docs/routing-policy.md`](versions/agy-subagents-gemini3.7flash/docs/routing-policy.md)：路由決策原理與維度分析（操作員手冊）。
- [`versions/agy-subagents-gemini3.7flash/tests/test_scenarios.md`](versions/agy-subagents-gemini3.7flash/tests/test_scenarios.md)：標準化評估與情境驗證案例。
- `reference/`：包含原始的 Claude Code + CLI 腳本參考架構。

## 授權

本專案採用 [MIT License](LICENSE)。
