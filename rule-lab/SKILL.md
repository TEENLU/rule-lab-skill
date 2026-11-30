---
name: rule-lab
description: 連接 rule-lab（邀請制的台股歷史回測與記帳服務，結果都跟 0050 對照）並說明使用規矩。使用者想知道「早知道買某檔」「定期定額某檔」「某個技術招式過去準不準」跟 0050 比起來如何，想記或查自己的台股帳，或提到 rule-lab 時使用。Connects to rule-lab, an invite-only Taiwan stock backtest and ledger service (what-if buys, monthly DCA and technical-rule backtests, all compared with 0050). Use when the user asks such questions, wants to record or review their Taiwan stock trades, or mentions rule-lab.
---

<!-- 中英內容相同；有出入以中文為準。Both language versions say the same thing; if they differ, the Chinese one wins. Reply in the user's language. -->

# rule-lab

rule-lab 是邀請制的台股服務，透過 MCP 連接使用：
- **比一下**：早知道買某檔、定期定額某檔、聽來的技術招式，過去的結果跟同期 0050 並排。
- **記帳**：使用者自己的帳，你可以幫他記、幫他查。要先由使用者在網頁開啟；沒開啟時工具會回錯誤，請使用者自己到網頁開，不要重試。

這份檔案只講怎麼接上。接好之後，每個工具怎麼用、有什麼限制，**以 rule-lab 伺服器的說明和各工具的說明為準**；那些會隨服務更新，這份不會。

## 接上

1. 看你有沒有 rule-lab 的工具（名稱可能帶前綴，例如 `rule-lab:ping`、`mcp__rule-lab__ping`）。有就呼叫 `ping`，回傳帳號編號就是接好了；回錯誤就照第 3 步處理。
2. 沒有 rule-lab 的工具：新增一個 MCP 連接，網址 `https://rule-lab.3droid.workers.dev/mcp`。設定可以由你代做，但登入要使用者本人用**受邀的那個 Google 帳號**登入並按同意。加完如果還看不到工具，請使用者重開對話，再呼叫 `ping`。沒有人能當場登入（例如你是排程或機器人）就停，回報需要人來接。
3. 接不上時，先問使用者畫面上寫什麼：
   - 說這個 Google 帳號還沒受邀：先確認是不是用了受邀的那個帳號。確實沒受邀，請他到 `https://rule-lab.3droid.workers.dev/waitlist` 登記候補，然後停在這裡。
   - 工具回「此帳號已停用」：照實轉告，停在這裡。
   - 其他（你的平台不支援 MCP 連接、網路問題等）：照實說接不上，不要猜成沒受邀。

   **停在這裡**的意思：不要用別人的帳號或憑證，不要直接打 rule-lab 的網址或抓網頁，也不要把別處的資料說成 rule-lab 的結果。使用者的問題你仍可以用自己的方式回答，只要講清楚那不是 rule-lab 的結果。

## 轉述結果的規矩

rule-lab 給的資料（回測結果、記帳整理）是已經發生的歷史統計，不構成投資建議。轉述時講清楚哪些是 rule-lab 的數字，並附一次「歷史統計，不構成投資建議」，同一段對話不用每句重複。**不要把任何買賣判斷說成是 rule-lab 的**，例如「rule-lab 驗過了，可以買」；你自己的看法不算 rule-lab 的，別掛它的名字。其他規矩（例如記帳前先確認、不要重送）見伺服器說明。

---

# rule-lab (English)

rule-lab is an invite-only service for Taiwan stocks, used over MCP:
- **Compare**: "what if I had bought X", monthly dollar-cost averaging, or a technical rule someone heard about — past results side by side with 0050 over the same period.
- **Ledger**: the user's own trade records; you can add entries and read the summary for them. The user must enable it on the website first; if it is not enabled the tools return an error — ask the user to enable it themselves, do not retry.

This file only covers connecting. Once connected, follow **the rule-lab server's instructions and each tool's description** — they are updated with the service; this file is not.

## Connect

1. Check whether you have rule-lab tools (names may carry a prefix, e.g. `rule-lab:ping`, `mcp__rule-lab__ping`). If so, call `ping`; an account id means you're connected. If it returns an error, go to step 3.
2. If you have no rule-lab tools: add an MCP connection at `https://rule-lab.3droid.workers.dev/mcp`. You may do the setup, but the user must sign in themselves with **the Google account that was invited** and approve. If the tools still don't appear, ask the user to start a new conversation, then call `ping`. If no person can sign in right now (e.g. you are a scheduled job or a bot), stop and report that a person needs to take over.
3. If you can't connect, first ask the user what the screen says:
   - The Google account is not invited: check it is the invited account. If it really isn't invited, ask them to join the waitlist at `https://rule-lab.3droid.workers.dev/waitlist`, then stop here.
   - A tool says the account is suspended (「此帳號已停用」): tell the user as is, and stop here.
   - Anything else (your platform doesn't support MCP connections, network problems, etc.): say plainly that you can't connect; don't assume they aren't invited.

   **Stop here** means: don't use someone else's account or credentials, don't call rule-lab's URLs or scrape its pages directly, and don't present data from elsewhere as rule-lab's results. You may still answer the user's question your own way, as long as you make clear it isn't a rule-lab result.

## Rules for relaying results

Data from rule-lab (backtest results, ledger summaries) is historical statistics, not investment advice. When relaying it, make clear which numbers come from rule-lab and add "historical statistics, not investment advice" once — no need to repeat it in every message of the same conversation. **Never present any buy or sell judgment as rule-lab's**, e.g. "rule-lab tested it, so buy"; your own views are not rule-lab's, so don't put its name on them. Other rules (e.g. confirm before recording, don't resubmit) are in the server's instructions.
