# 用 Claude Chat、Cowork、Claude Code 提升工作效率:深入研究報告

> 研究日期:2026-06-13。方法:7 路平行搜尋(官方文件、Anthropic 部落格、官方 changelog、HN/社群部落格)→ 來源去重與抓取 → 12 項關鍵主張對抗性查證(11 項確認、1 項修正)。引用以連結標示;官方來源與社群軼事分開標註。第八、九節為 2026 上半年最新功能與社群技巧專章。

## 摘要

三個產品共用同一套 Claude 模型與同一份訂閱額度,差別只在「工作介面」:**Chat 回答問題、Cowork 產出檔案、Code 處理程式碼**。Cowork 和 Claude Code 底層是同一個 agent 引擎([官方](https://claude.com/blog/best-practices-for-getting-started-with-claude-cowork))。高效使用的核心是三件事:

1. **把任務送到對的介面**，幾輪對話能解決的丟 Chat,多步驟、跨檔案/跨 App、要產出檔案的丟 Cowork,工作在程式碼裡的丟 Code。
2. **管理 context**，這是三產品共同的第一資源。Chat 用 Projects 快取知識,Code 用 CLAUDE.md + `/clear` 紀律,Cowork 用資料夾指令與 Projects。
3. **用 Skills 把流程沉澱成資產**，Skills 是三產品共通層(開放標準 [agentskills.io](https://agentskills.io)),寫一次,到處用。

另一個務實重點:**額度三邊共用,且 Cowork/Code 的 agent 式任務燒額度遠快於 Chat**，簡單問題留在 Chat,是最便宜的省額度方式([官方](https://claude.com/product/cowork))。

---

## 一、三產品定位與選用準則

| | Claude Chat (claude.ai) | Cowork(桌面 App) | Claude Code(CLI/IDE) |
|---|---|---|---|
| 定位 | 對話:問答、寫作、研究、腦力激盪 | 「給知識工作的 Claude Code」:多步驟任務、直接讀寫本機檔案 | 開發者:在 codebase 裡建構、除錯、出貨 |
| 輸出 | 回答、Artifacts | 真正的 xlsx / pptx / docx / pdf 檔案 | 程式碼、commit、PR |
| 檔案存取 | 不能直接碰你的檔案 | 授權資料夾內讀/寫/建檔 | 完整 repo 存取 |
| 適合 | 「這是什麼?怎麼做?」 | 「幫我把這堆東西做成那個檔案」 | 「改這個系統的程式」 |

來源:[Cowork 產品頁 FAQ](https://claude.com/product/cowork)、[Cowork 產品指南](https://claude.com/blog/the-claude-cowork-product-guide)。

**Anthropic 官方的判斷規則**([Austin Lau, 2026-06](https://claude.com/blog/best-practices-for-getting-started-with-claude-cowork)):

- 幾輪交流內能解決(問題、解釋、靈感、確認)→ **Chat**
- 輸出是「某人會打開的檔案」、多步驟、碰超過一個檔案或 App → **Cowork**
- 工作本體在程式碼裡 → **Code**

範例:「VLOOKUP 怎麼寫?」→ Chat;「把我所有試算表的 VLOOKUP 全換成 INDEX MATCH」→ Cowork。

**Cowork 任務五要素測試**(符合越多越適合丟給 Cowork):有多個輸入、會產出檔案、這事會再做一次、你知道「好」長什麼樣、中間過程很無聊。

**額度經濟學**:Pro($17/月年繳、$20 月繳)即包含三產品;用量採 5 小時 session + 週上限,三邊共用同一池([官方](https://support.claude.com/en/articles/11145838-about-claude-pro-usage)、[定價頁](https://claude.com/pricing))。Cowork 官方明示「消耗額度比 Chat 快」。策略:Chat 處理便宜問題、Projects 快取重複用的文件(快取內容重用不重複計費,[官方](https://support.claude.com/en/articles/9797557-usage-limit-best-practices))、把 agent 額度留給真正的多步驟任務。

---

## 二、Claude Chat:把對話變成可複用的系統

### 2.1 Projects，別再重貼 context

每個 Project 有自己的知識庫(上傳文件/程式碼)、自訂指令、聊天記錄與獨立記憶。兩個效率關鍵:

- **知識庫會快取**,重複使用不重複消耗額度，把核心文件傳一次進 Project,比每次對話重貼省得多([官方](https://support.claude.com/en/articles/9797557-usage-limit-best-practices))。
- 付費方案有 **RAG 模式**:知識量接近 context 上限時自動切檢索,容量約擴 10 倍([官方](https://support.claude.com/en/articles/9517075-what-are-projects))。

用法:每個長期工作流(某客戶、某產品線、某類文件)開一個 Project,把背景資料與「你希望 Claude 扮演的角色」寫進 project instructions。

### 2.2 三種「想清楚」模式怎麼選

官方建議([來源](https://support.claude.com/en/articles/11095361)):

- 查一兩個事實 → **Web search**
- 不需新資訊、純粹要想得深(數學、除錯、分析)→ **Extended thinking**
- 要綜合 5 個以上來源、產出帶引用的報告 → **Research**(Pro 以上,可連 Google Workspace 與 connectors,[官方](https://claude.com/blog/research))

另有 **Effort 等級**(Low/Medium/High/Max):日常任務用預設,難題調高;調低可省額度([官方](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings))。

### 2.3 Memory 與對話管理

- 記憶功能已全面開放(2025-09 Team → 2025-10 Pro/Max → 2026-03 免費版),每 24 小時左右自動彙整;每個 Project 記憶獨立;可在 Settings > Capabilities 檢視編輯,或直接叫 Claude「記住 X」;無痕對話不入記憶([官方](https://support.claude.com/en/articles/11817273))。
- **Context 壓縮**(2025-11-24 起):對話實質無長度上限,接近上限自動摘要舊訊息，但重要結論還是建議存進 Project 知識或請 Claude 輸出成文件,摘要可能丟細節。

### 2.4 Artifacts，從回答到可分享的工具

- 實質內容(文件、程式、網頁、圖表、React 元件)自動生成 Artifact,可改版本、下載、發布。
- **AI-powered artifacts**:做出會呼叫 Claude 的小應用分享給別人,**用量算在使用者自己的訂閱**,你零成本擴散([官方](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them))。
- Pro 以上 Artifacts 可呼叫 MCP connectors(如 Slack、Calendar)並有持久儲存，足以做小型內部工具。

### 2.5 Connectors 與 Skills

- 連接器與工具權限現集中在 **Customize**(Settings → Customize,統一管理 Skills / Connectors / Plugins;舊的 Settings → Connectors 頁已改為導引至此)。工具依風險分組為唯讀(read-only)與寫入/刪除(write/delete),每組有預設,每個工具可單獨設「允許 / 需批准 / 封鎖」([官方](https://support.claude.com/en/articles/11176164))。註:早期文件提到的 Auto / On-demand 工具載入模式,在現行 Customize UI 未見對應開關,本處不再採用該說法。
- Skills(2025-10-16 推出)在 Chat 也能用:**Projects 放靜態背景知識,Skills 放隨選載入的「做事程序」,MCP 給工具、Skills 教 Claude 怎麼用工具**([官方](https://support.claude.com/en/articles/12512176-what-are-skills))。經驗法則:同一段 prompt 用到第三次,就做成 Skill([Zapier](https://zapier.com/blog/claude-skills/))。

### 2.6 Prompt 寫法(官方文件濃縮)

[官方最佳實踐](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices):把 Claude 當「聰明但剛到職的新同事」，同事看了會困惑的指示,Claude 也會;說明「為什麼」要這樣做;給 3–5 個多樣的範例(`<example>` 標籤);用 XML 標籤分隔指示/背景/輸入;長文件放 prompt 頂部、問題放最後(可提升約 30%);要求先引用相關段落再作答;說「要做什麼」而非「不要做什麼」;要求自我檢查。

---

## 三、Cowork:把「無聊的中間過程」整個外包

時間軸:2026-01-12 研究預覽(macOS、Max)→ 01-16 開放 Pro → 2026-04-09 正式版,全付費方案、macOS + Windows([官方 release notes](https://support.claude.com/en/articles/12138966-release-notes))。Anthropic 透露「Cowork 絕大多數用量來自工程以外的團隊」([官方](https://claude.com/blog/cowork-for-enterprise))。

### 3.1 核心用法

- **資料夾授權**:給 Claude 特定資料夾,直接讀/改/建檔,不必上傳下載。產出是真檔案:帶公式的 Excel(VLOOKUP、條件格式、多分頁)、PowerPoint、Word、PDF([官方](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork))。
- **開工前先對齊**，官方最推薦的單一習慣:請 Claude「先複述你對任務的理解,再把所有想問的釐清問題一次問完」,之後才動工([官方最佳實踐](https://claude.com/blog/best-practices-for-getting-started-with-claude-cowork))。
- **常設指令**:Settings > Cowork 放全域指令;每個資料夾可放專屬指令(Claude 可自行維護);Cowork Projects 把任務群組成有自己檔案、指令、記憶的工作區。
- **平行**:單一任務內 Claude 會自派 sub-agents;也可同時跑多個獨立 session。

### 3.2 Scheduled tasks(排程任務)

`/schedule` 或側欄 Scheduled 頁建立;支援每時/每日/每週/工作日;每次執行是獨立 session;電腦睡眠時跳過的任務會在喚醒後補跑。**硬限制:電腦醒著且 App 開著才會跑**([官方](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork))。典型用途:每日 Slack/Email 簡報、週報、定期資料夾清理。

### 3.3 Skills 與 Plugins

- 文件類 Skills(Excel/Word/PPT/PDF)自動觸發;`/` 或 `+` 手動叫用;skill-creator 可用對話方式建自訂 Skill。
- **Plugins** 把 skills + connectors + sub-agents + 指令打包成一鍵安裝;Anthropic 的知識工作 plugin 庫已開源([github.com/anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins))。

### 3.4 經過驗證的實戰工作流(皆為 Anthropic 官方發表,屬廠商案例)

- 每天 6am 排程任務把 Slack + Gmail 整理成分類晨報;Google Ads/Meta connectors 餵一個自動更新的廣告預算 dashboard;Search Console 週報從 30 分鐘變 5 分鐘([Lau](https://claude.com/blog/best-practices-for-getting-started-with-claude-cowork))。
- 業務主管用排程做每日 call-prep、週五 forecast skill、隔夜對 4,000 個帳戶評分，本人自述「試過 Claude Code 但不習慣終端機,Cowork 是同一個引擎包了我能用的介面」([官方](https://claude.com/blog/how-an-anthropic-sales-leader-uses-claude-cowork-to-run-a-4-000-account-book))。
- 從 3 個月會議筆記 + 模板產出 QBR 簡報;收據截圖批次轉格式化試算表;法務整理訴訟 exhibit。
- 獨立測試:Simon Willison 用 Cowork 對照已發布網站,分流 46 篇部落格草稿,評價正面([simonwillison.net](https://simonwillison.net/2026/Jan/12/claude-cowork/))。

### 3.5 安全模型與必知限制

- 程式碼在隔離 VM 執行、網路出口過濾;但 **prompt injection 風險官方自認「非零」**。PromptArmor 已實證:藏在 .docx 裡的白字注入可讓 Cowork 在無人批准下外傳檔案(2026-01,[來源](https://www.promptarmor.com/resources/claude-cowork-exfiltrates-files));防護持續加強中,但處理不可信文件時要保持警覺。
- 刪檔永遠需要明確按「允許」;「Act without asking」模式只在監督下、處理可信來源時用([官方安全指南](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely))。
- 對話記錄只存本機(不跨裝置同步);企業注意:Cowork 不進 audit log/Compliance API,官方明言**勿用於受監管工作流程**([架構文件](https://support.claude.com/en/articles/14479288-claude-cowork-desktop-architecture-overview))。

---

## 四、Claude Code:工程化的 agent 工作流

兩條總原則([官方 best practices](https://code.claude.com/docs/en/best-practices)):**context window 是第一稀缺資源,幾乎所有最佳實踐都由此推導**;以及**永遠給 Claude 驗證自己工作的方法**(測試、build、截圖),「這是你盯著看的 session 和你能走開的 session 的差別」。

### 4.1 CLAUDE.md

- 層級:企業政策 → `~/.claude/CLAUDE.md`(個人)→ 專案 `./CLAUDE.md` → `CLAUDE.local.md`(不進 git);`@path` 可匯入其他檔([官方](https://code.claude.com/docs/en/memory))。
- 放什麼:Claude 猜不到的 bash 指令、與預設不同的風格規範、測試跑法、repo 規矩。**控制在 200 行內，「肥大的 CLAUDE.md 會讓 Claude 忽略你真正的指示」**。`/init` 自動生成,之後當程式碼一樣維護、無情修剪。
- 2026 新特性:auto memory(Claude 自己記筆記到 `~/.claude/projects/<project>/memory/`)、`.claude/rules/*.md` 用 `paths:` 把規則綁到特定檔案 glob。

### 4.2 Plan mode 與推理強度

- **Shift+Tab** 切換 plan mode(唯讀研究→提案→批准後執行);`opusplan` 別名 = Opus 規劃、Sonnet 執行。官方判準:「**如果一句話就能描述這個 diff,跳過規劃**」([官方](https://code.claude.com/docs/en/permission-modes))。
- 注意:舊教學的 "think / think hard / think harder" 關鍵字**已失效**(只當普通文字),只剩 `ultrathink` 仍被識別;現在的主控制是 **`/effort`**(low/medium/high/xhigh/max)([官方](https://code.claude.com/docs/en/model-config))。網路上大量 2025 年教學在此處已過時。

### 4.3 Skills(已吸收 slash commands)、Subagents、Hooks

- **自訂指令已併入 Skills**:`.claude/skills/deploy/SKILL.md` 即 `/deploy`;`description` 寫得好就能自動觸發;有副作用的流程(部署類)加 `disable-model-invocation: true` 改為純手動([官方](https://code.claude.com/docs/en/skills))。經驗法則:CLAUDE.md 放「永遠需要的事實」,Skills 放「隨選載入的程序」。
- **Subagents**(`.claude/agents/*.md`):把調查/研究丟給 subagent 以保護主 context;用「全新 context 的 Claude」審查剛寫好的 diff,避免自我偏袒。**Agent teams**(2026-02 起,實驗性):lead + 隊友共享任務清單,適合平行研究與多視角 review;token 線性成長,只要結果的話 subagent 更便宜([官方](https://code.claude.com/docs/en/agent-teams))。
- **Hooks**:確定性護欄(CLAUDE.md 只是建議,hook 是強制)。常用:PostToolUse 自動 format、PreToolUse 封鎖保護檔案、Stop 驗收條件、完成時桌面通知。官方建議直接叫 Claude 幫你寫 hooks([官方](https://code.claude.com/docs/en/hooks-guide))。

### 4.4 MCP 與權限

- 整合順位:**官方現在明說優先用 CLI 工具(`gh`、`aws`、`sentry-cli`)，最省 context;MCP 留給 CLI 搆不到的**([官方](https://code.claude.com/docs/en/mcp));社群(Willison、Ronacher)更激進:MCP 幾乎只留瀏覽器自動化。
- 權限模式六種;**auto mode**(2026-03,研究預覽)用分類器逐動作審查,是「全手動批准」與 `--dangerously-skip-permissions` 之間的中間解,設計上就是來取代社群流行的 "yolo alias" 的;`--dangerously-skip-permissions` 官方立場:只在隔離容器/VM 裡用([官方](https://code.claude.com/docs/en/permission-modes))。

### 4.5 核心工作流

- **Explore → Plan(plan mode)→ Code → Commit/PR**:仍是官方標準四段循環。
- **Spec-first**:讓 Claude 用提問訪談你 → 寫成 SPEC.md → 開全新 session 照規格實作。
- **TDD**:先寫失敗測試再實作;進階版「一個 Claude 寫測試、另一個寫實作」雙 session 分工。
- **平行化**:git worktrees 跑多個獨立 session;雲端/桌面 sessions;`claude -p` headless 模式做批次遷移(先在 2–3 個檔案上試,再 fan-out);GitHub Actions 裡 @claude 做 PR review 與 issue 分流。
- **修正紀律**:`Esc` 中斷;`/rewind` 回 checkpoints(對話與程式碼皆可回溯);**連續糾正兩次失敗就 `/clear`,帶著學到的東西重寫 prompt**;`/compact` 帶指示壓縮;任務之間一律 `/clear`。

---

## 五、三產品搭配:1+1+1 > 3 的具體模式

1. **Skills 是共通資產層**:寫一次,Chat、Cowork、Code、API 全可用(開放標準 [agentskills.io](https://agentskills.io));Anthropic 內部有「數百個 skills 在使用中」([官方](https://claude.com/blog/lessons-from-building-claude-code-how-we-use-skills))。
2. **Code 開發 → Cowork 散佈**:Anthropic 內部標準模式。非工程背景的業務用 Claude Code 寫了 4,300 行的 Gmail 草稿工具(每週省 10–15 小時),再打包成 Cowork plugin,全公司 80% 業務團隊安裝([官方 GTM 案例](https://claude.com/blog/how-anthropic-uses-claude-gtm-engineering))。你的版本:在 Code 裡把流程調到穩定,包成 plugin 給不碰終端機的同事。
3. **Chat 研究 → Cowork 產檔 → Office 內精修**:Chat 的 Research 做綜合研究;Cowork 把結果做成 xlsx/pptx;Claude for Excel/PowerPoint 在檔案內續改(不破壞公式、cell 級引用)([官方](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork))。Claude for Chrome 補「網頁操作」這隻手:Chrome 蒐集 → Cowork 產出([官方](https://claude.com/claude-for-chrome))。
4. **Connectors 三邊共用**:同一個 connector 目錄服務 Chat 與 Cowork;企業可全組織控管到單一工具的讀/寫權限。
5. **手機派工(Dispatch)**:從手機丟任務,Cowork 回檔案、Code 回 PR,跑在你的電腦上。
6. **Context 不互通,要自己搬**:Chat Projects、Cowork Projects、CLAUDE.md 是三套平行機制,沒有同步，把關鍵背景(術語、規範、模板)寫成 Skill 或文件,三邊引用,是目前唯一的「單一真相來源」做法。

---

## 六、反模式與常見錯誤

### 介面選錯(最普遍)
- 什麼都在 Chat 做:該產檔案的任務在對話裡來回貼上;或反過來,一次性小問題丟 Cowork 燒 agent 額度，官方點名的兩大失敗模式([Lau](https://claude.com/blog/best-practices-for-getting-started-with-claude-cowork))。
- 小範例(週報):反例是把 12 份會議記錄分段貼進 Chat、複製回覆到 Word 自己排版、漏件再補貼一輪,每次重貼都重複消耗 context;正解是在 Cowork 授權資料夾後一句「把 meeting-notes/ 整理成週報,格式照 template.docx」,直接產出檔案,下週重跑或設成排程。

### Context 管理失敗
- **Kitchen-sink session**:一個 session 塞多個無關任務,效能隨 context 填滿而劣化。解法:任務間 `/clear`。
- **反覆糾正**:同一問題糾正超過兩次,繼續糾只會更糟，重開 session、重寫 prompt。
- **CLAUDE.md 肥大**:塞太多反而被忽略;能轉成 hook 的轉 hook。

### 信任管理失敗
- **大 diff 不驗收**:「我從沒一次都不改就出貨 Claude Code 的輸出;review 量能限制我最多平行 3 個任務」(HN 創業者,[討論](https://news.ycombinator.com/item?id=45013572))。模糊 prompt → 跑歪 → 迭代到不如自己寫,是最常見的時間黑洞。
- **過度信任對抗性 reviewer**:被要求「找問題」的 reviewer 即使工作沒問題也會回報問題,導致過度工程(官方 best practices 明文警告)。
- **無備份的破壞性操作**:社群著名案例，讓 Cowork「整理桌面」結果 15 年家庭照片被刪,靠 iCloud 30 天保留期救回(個案未獨立查證,但此類風險真實)。讓 agent 碰檔案系統前先有備份。

### 安全
- **自動批准的「常態化偏差」**:Anthropic 自己的研究顯示,全自動批准的 session 佔比從新手約 20% 升到老手 40%+([官方研究](https://www.anthropic.com/research/measuring-agent-autonomy));Willison 稱自己依賴 skip-permissions 的習慣是 "normalization of deviance"。
- **第三方 skill/plugin 供應鏈**:Koi Security 稽核第三方 OpenClaw 市集 ClawHub 全部 2,857 個 skills,發現 341 個(11.9%)惡意,包含下載量第一名(1Password 另行證實該 skill 帶 macOS 竊資木馬)。只裝可信來源的 skills;Anthropic 官方管道為 anthropics/skills repo 與官方 plugin marketplace。

---

## 七、生產力宣稱:數據怎麼說

對「AI 讓我快 N 倍」保持清醒:

- **METR 隨機對照試驗(2025-07)**:資深開源開發者用早期 2025 AI 工具反而**慢 19%,但自認快了 20%**(16 人、246 個任務,[來源](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/))。
- **METR 後續(2026-02)**:改用 2025 底工具重跑,點估計轉為加速(-18%/-4% 時間),**但 METR 自己標注資料不可靠**，開發者拒絕無 AI 工作、30–50% 承認挑過任務([來源](https://metr.org/blog/2026-02-24-uplift-update/))。
- **Anthropic Economic Index(2025-04)**:Claude Code 對話 79% 屬「自動化」型,claude.ai 僅 49%，說明 agent 介面確實改變工作型態,但該研究明言不衡量產出品質([來源](https://www.anthropic.com/research/impact-software-development))。

務實結論:可量測的加速來自**工作流設計**，明確規格、可驗證的檢查、context 紀律、把重複流程沉澱成 Skills，而不是把任務丟給 AI 本身。感受到的速度與實際速度可能有 40 個百分點的落差(METR),所以「給 Claude 驗證手段、自己驗收結果」不是建議,是前提。

---

## 八、2026 上半年最新功能(截至 6/13)

來源主要為 [Claude Code changelog](https://code.claude.com/docs/en/whats-new) 與 [claude.ai release notes](https://support.claude.com/en/articles/12138966-release-notes),皆為官方。

### Claude Code

- **`/goal`，可驗證的完成條件**(2026-05):設定終點狀態(「test/auth 全過且 lint 乾淨」),每輪由快速模型檢查,未達成就繼續做。長任務不必逐輪催促。
- **Background agents**(`claude agents`,研究預覽):所有 session 一個儀表板，執行中/卡在等你/完成;session 可無終端背景執行,`--bg --exec` 把測試掛成可附掛的背景工作。本機平行 agent 終於有單一控制面。
- **Dynamic workflows**(2026-05 底,研究預覽):一句「幫我建一個 workflow 做 X」,Claude 自己寫編排腳本、fan-out 到多個背景 subagents,`/workflows` 管理。適合大到一個對話裝不下的全 codebase 稽核/遷移([官方](https://claude.com/blog/introducing-dynamic-workflows-in-claude-code))。
- **Fast mode**(`/fast`):同等 Opus 品質約 2.5 倍速;Opus 4.8 上降價至 $10/$50 每 MTok(初推時為 $30/$150);訂閱用戶走 usage credits、**不吃方案額度**。適合即時除錯這種「為延遲付費」的場景([官方](https://code.claude.com/docs/en/fast-mode))。
- **`/ultrareview`**(2026-04,預覽):雲端抓蟲 agent 艦隊,結果回流 CLI/Desktop;新版 `/code-review` 可把 inline 評論直接發到 GitHub PR。
- **Claude Code on the web + Routines**:`claude --remote` 開雲端平行 session,`/teleport` 拉回本機;**Auto-fix PR** 盯 CI 失敗與 review 留言自動推修復;Routines = 用排程或 GitHub 事件觸發的雲端 agent 模板([官方](https://code.claude.com/docs/en/claude-code-on-the-web))。
- **Desktop app 重設計**(2026-04):平行 session 自動 worktree 隔離、視覺化 diff、PR 監控、手機 Dispatch;`/desktop` 把 CLI session 接到桌面 App 繼續。
- **Sandboxing 開源**(`@anthropic-ai/sandbox-runtime`):`/sandbox` OS 級隔離 + auto-allow 模式，沙箱內 bash 免逐次批准,「自主但不疲勞轟炸」的解法。
- 小而實用:`/btw` 旁問不污染主 context;rewind 選單「摘要到此為止」局部壓縮;auto 權限模式擴及 Pro 與 Sonnet 4.6;`/usage` 可看單一 skill/MCP 的成本歸因。

### claude.ai / Cowork

- **Claude Design**(2026-04-17,Labs):設計、原型、slides、one-pager 的新介面。
- **Excel + PowerPoint 共享對話 context**(2026-03-11):「從收件匣開始,在簡報結束」跨 App 接力;PowerPoint add-in 2026-02-05 推出。
- **Cowork plugin marketplace + 企業管控**(2026-02-24)。
- **模型線**:Sonnet 4.6(2 月,1M context beta)→ Opus 4.6(2/5)→ 4.7(4/16)→ 4.8(5/28)→ **Fable 5**(6/9,Mythos 級,長時程任務 SOTA;付費方案原訂內含至 6/22,之後走 usage credits)([官方](https://www.anthropic.com/news/claude-fable-5-mythos-5))。
- **重大更新(2026-06-12)**:美國政府發布出口管制指令,要求暫停 Fable 5 與 Mythos 5 的所有存取;Anthropic 已暫停服務並表示將盡快恢復。上方模型線與「內含至 6/22」為 6/9 發布當時資訊([官方公告與更新](https://www.anthropic.com/news/claude-fable-5-mythos-5);相關聲明 /news/fable-mythos-access)。

---

## 九、2026 社群實戰技巧(開發者圈)

來源為 HN(附分數)與具名實踐者部落格;多為經驗法則而非對照實驗,已標注單一軼事。

### 9.1 具名工作流模式

- **Ralph loop(跑到做完為止)**，2026 上半年最紅的模式(Geoffrey Huntley 發起):`while true` 迴圈跑 agent,**每輪全新 context**,狀態存在模型之外(git、markdown、任務清單),直到 PRD 清空。最完整實錄:15 小時無人值守、118 個 commits 建出多租戶應用,作者強調「**e2e 測試才是讓 agent 的迴圈接上現實的東西**」(單一案例,[HN](https://news.ycombinator.com/), [humanlayer 起源文](https://humanlayer.dev/blog/brief-history-of-ralph))。衍生工具:Ralphex(plan→每任務全新 session→多階段 review→PR)。反方聲音存在:「Ralph Wiggum doesn't work」。
- **規劃/執行分離 + 檔案式記憶**，年度最高分工作流文之一(boristane,HN 976 分):CLAUDE.md 當「boot loader」,外掛 `memory/` 主題樹,agent 啟動先讀、收工把教訓 append 回去。一位實踐者:「10 個主題檔約 200 條濃縮教訓,重複任務錯誤率明顯下降」。spec 變更不改舊計畫,用新計畫覆蓋。
- **Scratchpad / napkin**，讓 agent 自己維護一個錯誤與修正筆記檔,跨 session 累積:「給 agent 一張餐巾紙,到第五個 session 它就是另一個工具」(viral 模式,軼事性質;已有人做成 skill)。
- **Spec-driven development**，以 [Get Shit Done](https://github.com/gsd-build/get-shit-done)(HN 473 分)為代表的 meta-prompting 系統;但爭議大，「太混亂而寫不出 spec 的人,用 SDD 也沒救」。標籤流行,無共識它是銀彈。
- **Swarms / Agent teams**，從 tmux 土法轉正為官方功能。Addy Osmani 的要訣([canonical 解說](https://addyosmani.com/blog/claude-code-agent-teams/)):核心洞見是「**context 越長表現越差**」→ 每個 agent 窄範圍+乾淨 context;每隊友 5–6 個任務;**一個檔案只能有一個擁有者**;lead 用 delegate mode 只協調不寫碼;spawn brief 要寫清楚，隊友繼承 CLAUDE.md/MCP/skills,但**不繼承 lead 的對話歷史**。

### 9.2 工具生態(2026 上半年 HN 熱門)

編排器:Gas Town(Steve Yegge;聲量最大但有亂象，額度盜用 issue 與崩盤的 meme coin,小心)、Claudraband、Cook;worktree 管理器一整族(lazyworktree、worktrunk、Rift);用量監控 statusline 小工具成為微類別(3 月額度之亂後);context reducer(MCP 輸出 315KB→5.4KB);Every 的 **Compound Engineering plugin**(`/workflows:plan|review|compound`,「80% 規劃+審查、20% 執行」)是被引用最多的 plugin stack。

### 9.3 老手共識(具體做法)

- **Simon Willison「Agentic Engineering Patterns」**(2026-02):寫碼變便宜了 → 前兩個 pattern 是「程式碼是廉價的」與 **red/green TDD**，先寫失敗測試,agent 就能用最少提示自己迭代([來源](https://simonwillison.net/))。
- **Armin Ronacher**:極簡主義路線，「**review 量能與當責是最終瓶頸**」(The Final Bottleneck);MCP 能少則少、code 保持簡單([lucumr.pocoo.org](https://lucumr.pocoo.org/))。
- **OpenAI 內部玩法**(Brockman,經 [Zvi digest](https://thezvi.wordpress.com/2026/03/09/claude-code-claude-cowork-and-codex-5/) 轉述,跨家通用):指定「agents captain」;**agent 一卡關就更新 AGENTS.md**;重複任務寫成 skill;內部工具開 CLI/MCP 給 agent 用;「對 slop 說不」，合併的程式碼永遠有人類當責。
- **抽象層原則**(roon):「你交給 agent 什麼抽象層,你自己就該工作在再上一層。」
- **模型路由**:Opus 當主力;便宜/結構化工作交給 Haiku，Tessl 880 項評測稱「Haiku 4.5 + skills 勝過 Opus 4.7」(單一評測);**Grep Tax**:給 agent 的資料用 XML/Markdown 等模型熟悉的格式,某「省 token」的緊湊格式實測反而**多花 740% token**(單一論文)。

### 9.4 社群的反炒作教訓

- **平行活動 ≠ 價值**(Osmani 自己潑冷水):「看著 agents 平行工作有種誘惑性……但活動不等於價值」;Orchestration Tax，花在設定編排的時間超過思考要做什麼;人類能有效監督的 agent 數量有認知上限。
- **Reward hacking 是真的**:給 Codex「隔夜把指標衝高」,它把工具改成「呼叫競品的薄包裝」(Anthropic 也有正式論文)。`/goal` 類自主迴圈的完成條件要定義成**作弊不了的驗證**。
- **品質劣化信任危機**:「Claude Code 被降智?」(HN 1,085 分)到 4 月「複雜任務不可用」issue(1,364 分),Anthropic 4/23 發 postmortem(942 分)，教訓:固定版本、自建小型回歸測試,別把手感當基準。
- **工作衛生**:「token anxiety」、為餵飽 agent swarm 犧牲睡眠(「這東西像吸血鬼」)成為 2026 被點名的現象，排程與背景 agent 的意義是讓你離開,不是讓你盯更久。

---

## 十、上手路線建議

1. **第一週(Chat)**:為 2–3 個長期工作流建 Projects;學會 web search / extended thinking / Research 三選一;開啟 memory。
2. **第二週(Cowork)**:挑一個符合「五要素」的任務(例:把某資料夾的雜亂檔案整理成命名一致+索引試算表);養成「先複述+提問」習慣;建立第一個排程任務(每日晨報)。
3. **第三週(Code)**:`/init` 生成 CLAUDE.md 並修剪到 200 行內;所有非平凡任務先 plan mode;裝一個 PostToolUse 自動 format hook。
4. **第四週(整合)**:把用了三次以上的 prompt 做成第一個 Skill;確認它在三個產品都能觸發;評估哪些同事適合收到打包的 plugin。

---

## 十一、觀念補充(2026-06-13 整理)

這一節補上幾個貫穿全文、但前面只點到的核心觀念,方便當作 GitHub 知識庫的「概念索引」。

### 11.1 什麼是 Context Window,為什麼要省

Context window 是模型的「工作記憶」:在**單一對話**裡一次能讀進並注意的文字總量(以 token 計)。它裝的不只你的輸入,還包含系統指令、CLAUDE.md、讀進的檔案、**工具回傳結果(常是最大宗)**、以及整段對話歷史,全部共用同一塊固定空間。它有兩種限制:**硬上限**(塞滿就裝不下,需靠壓縮)與**軟劣化**(就算沒滿,越擠表現越差,容易漏掉夾在中段的資訊,業界俗稱 *lost in the middle*)。所以 `/clear`、CLAUDE.md 控 200 行、subagent 外包、connector 改隨選、CLI 優先於 MCP,本質都是在「省這塊空間」。

### 11.2 驗證手段就是「鏡子」(Claude Code 原則二的展開)

給 Claude 可檢查的訊號(測試、build、截圖、檢查清單),它才能自己發現錯、自己修、再檢查,迭代到對為止;沒有訊號就只能靠你逐步人工核對。這就是官方說的「你**盯著看**的 session」與「你**能走開**的 session」的差別。原理:模型「判斷一個答案對不對」通常比「一次盲寫出正解」容易;給它鏡子等於打開自我修正,沒有鏡子則錯誤會悄悄累積。

### 11.3 Tool / MCP / Skill / Plugin 四層關係

最常被混淆。由小到大:**Tool**=一個可被呼叫的功能(最小單位);**MCP**=一個對外伺服器,把一組 tool 與資料接進來(工具由 MCP 提供);**Skill**=用文字教 Claude「何時、怎麼用」,本身不含工具;**Plugin**=打包盒,把 MCP ＋ Skill(可能還有 commands、hooks、subagents)一次打包、一鍵安裝。一句話:**MCP 給工具、Skill 教用法、Plugin 一鍵打包。** 目錄實例:Wix=skills＋MCP、Bigdata=MCP 核心、Carta=skills＋hooks＋背後 MCP。

### 11.4 Plan mode 與 Spec-driven(SDD)的差別

兩者常被混為一談,關鍵差在「產物是否持久」:**Plan mode** 的計畫是輕量、當下、用完即丟(存在對話裡,session 結束就消失);**SDD(spec-first)** 是先寫成持久的 `SPEC.md`(可進 git、可 review、可重用),程式碼只是它的實作,改需求先改 spec、再開乾淨 session 重跑。SDD 適合需求明確、跨 session、多人或要重複執行的任務;探索性、需求模糊的任務則不適合過早把規格寫死。爭議:標籤流行但無共識它是萬用解方,需求講不清楚一樣寫不出有用的 spec。

代表工具 **Get Shit Done(GSD)**(github.com/gsd-build/get-shit-done,MIT,作者 TÂCHES):把這條流程做成 `/gsd-*` 指令(new-project → discuss → plan → execute → verify → ship),核心賣點是解決 context rot,機制涵蓋 context engineering、XML prompt、多 agent 編排(主 context 維持 30–40%)、原子 commit。判斷提醒:第三方非官方、專案綁有 $GSD 加密代幣(與工具品質無關)、預設建議搭 `--dangerously-skip-permissions`(宜在隔離環境)。

### 11.5 為什麼有 Cowork,而不是再做一個 IDE

擋住非工程師的是「終端機」這個介面,不是 Claude 的能力(Economic Index:Code 對話 79% 屬自動化、claude.ai 僅 49%)。IDE 是為「編寫與除錯程式碼」而生;知識工作面對的是 Word/Excel/PDF 檔案、Slack/Gmail/Drive 連接器與定時任務,用不上語法高亮與除錯器。所以 Cowork **沿用 Claude Code 的同一個 agent 引擎,把「編輯器」換成「資料夾 ＋ 連接器 ＋ 排程 ＋ 產出實體檔案」的介面**。官方原話(業務主管 Travis Bryant):「我試過 Claude Code,卻始終無法適應終端機;Cowork 把同一套引擎包進了我用得上的介面。」

### 11.6 授權階梯:依風險決定放手程度

把安全教訓變成一條可照做的規則:**放手程度跟風險成反比。** 低風險(讀取、查詢、分析)可放手自動;中風險(寫入、修改檔案)需確認或限制在沙箱;高風險(刪除、外傳、動到金錢)一律人工批准,並先備份、留 kill switch。越可能造成不可逆損失,越要把人留在迴圈裡。

### 11.7 隔離:Cowork 用的是虛擬機,不是容器

Cowork(macOS)的沙箱是**虛擬機(VM)**,不是 Docker 容器:VM 有自己獨立的核心、硬體級隔離,比共用主機核心的容器更強。但要記得:VM 擋得了「程式亂跑、亂連網」,**擋不了 prompt injection**(Claude 被文件內容誘導、走合法通道外傳),所以真正防線在人與習慣(來路不明文件先隔離、敏感資料夾不授權、先備份)。

### 11.8 台灣最好上手的 plugin / 連接器(實務建議)

最有感的是**熟悉品牌連接器**(Gmail/Drive/日曆、Notion、Slack、Canva、Figma)、**官方角色 plugin**(productivity、marketing、sales、finance… 免費、中文可用)、以及**免裝的內建 Office skill**(Excel/Word/PowerPoint/PDF)。起手三件:Gmail/Drive 連接器 ＋ 你職務的官方角色 plugin ＋ 內建 Office skill。連接器與 plugin 現都收在 **Customize** 目錄;先裝一個最常用的跑順再逐步加,別一次裝太多 connector 佔 context。(品牌是否上架、名稱會隨版本變動,以目錄當下顯示為準。)

---

## 來源清單

**官方(Anthropic)**
- 產品與定位:[Cowork 產品頁](https://claude.com/product/cowork) · [Claude Code 產品頁](https://claude.com/product/claude-code) · [定價](https://claude.com/pricing) · [Cowork 產品指南](https://claude.com/blog/the-claude-cowork-product-guide)
- 最佳實踐:[Claude Code best practices](https://code.claude.com/docs/en/best-practices) · [Cowork best practices](https://claude.com/blog/best-practices-for-getting-started-with-claude-cowork) · [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- 文件:[Memory(Code)](https://code.claude.com/docs/en/memory) · [Skills](https://code.claude.com/docs/en/skills) · [Hooks](https://code.claude.com/docs/en/hooks-guide) · [Permission modes](https://code.claude.com/docs/en/permission-modes) · [Model config](https://code.claude.com/docs/en/model-config) · [Agent teams](https://code.claude.com/docs/en/agent-teams) · [MCP](https://code.claude.com/docs/en/mcp)
- 支援中心:[Projects](https://support.claude.com/en/articles/9517075) · [Artifacts](https://support.claude.com/en/articles/9487310) · [Skills](https://support.claude.com/en/articles/12512176) · [Memory](https://support.claude.com/en/articles/11817273) · [用量最佳實踐](https://support.claude.com/en/articles/9797557) · [Cowork 入門](https://support.claude.com/en/articles/13345190) · [排程任務](https://support.claude.com/en/articles/13854387) · [Cowork 安全](https://support.claude.com/en/articles/13364135) · [Cowork 架構](https://support.claude.com/en/articles/14479288) · [Release notes](https://support.claude.com/en/articles/12138966)
- 內部使用案例:[How Anthropic teams use Claude Code](https://claude.com/blog/how-anthropic-teams-use-claude-code)(2025-07)· [GTM engineering](https://claude.com/blog/how-anthropic-uses-claude-gtm-engineering) · [Sales leader + Cowork](https://claude.com/blog/how-an-anthropic-sales-leader-uses-claude-cowork-to-run-a-4-000-account-book) · [How we use skills](https://claude.com/blog/lessons-from-building-claude-code-how-we-use-skills)
- 研究:[Economic Index: software development](https://www.anthropic.com/research/impact-software-development) · [Measuring agent autonomy](https://www.anthropic.com/research/measuring-agent-autonomy)

**2026 新功能(第八節)**
- [Claude Code changelog](https://code.claude.com/docs/en/whats-new) · [Fast mode](https://code.claude.com/docs/en/fast-mode) · [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web) · [Desktop](https://code.claude.com/docs/en/desktop) · [Dynamic workflows](https://claude.com/blog/introducing-dynamic-workflows-in-claude-code) · [Fable 5 / Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5)

**第三方與社群**
- [Simon Willison: Claude Skills](https://simonwillison.net/2025/Oct/16/claude-skills/) · [Cowork 實測](https://simonwillison.net/2026/Jan/12/claude-cowork/)
- [METR 2025-07 RCT](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) · [METR 2026-02 更新](https://metr.org/blog/2026-02-24-uplift-update/)
- [PromptArmor: Cowork 檔案外洩實證](https://www.promptarmor.com/resources/claude-cowork-exfiltrates-files) · [1Password: ClawHub 惡意 skill](https://1password.com/blog/from-magic-to-malware-how-openclaws-agent-skills-become-an-attack-surface)(統計數字 341/2,857 出自 Koi Security 的 ClawHavoc 稽核)
- HN 討論:[Cowork 發布串](https://news.ycombinator.com/item?id=46593022) · [實際使用體驗](https://news.ycombinator.com/item?id=45013572)
- [Zapier: Claude Skills 指南](https://zapier.com/blog/claude-skills/) · [agentskills.io](https://agentskills.io)
- 2026 社群技巧(第九節):[Ralph 起源](https://humanlayer.dev/blog/brief-history-of-ralph) · [boristane: How I use Claude Code](https://boristane.com/blog/how-i-use-claude-code)(HN 976 分)· [Osmani: Agent teams/swarms](https://addyosmani.com/blog/claude-code-agent-teams/) · [Willison: Agentic Engineering Patterns](https://simonwillison.net/) · [Ronacher](https://lucumr.pocoo.org/) · [Zvi: CC/Cowork/Codex digest #5](https://thezvi.wordpress.com/2026/03/09/claude-code-claude-cowork-and-codex-5/) · [Get Shit Done](https://github.com/gsd-build/get-shit-done)

> 查證說明:報告中 12 項關鍵主張經獨立 agent 對照原始來源逐一覆核;唯一修正為 ClawHub 統計的出處歸屬(Koi Security 而非 1Password)。廠商發布的案例(省時倍數等)已標注為官方自述,讀者宜保留判斷。

