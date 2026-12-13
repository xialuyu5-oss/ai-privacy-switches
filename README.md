# AI Privacy Switches

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **[Gallery](https://crazysop.github.io/projects/ai-privacy-switches/)**

<a href="https://crazysop.github.io/projects/ai-privacy-switches/"><img align="right" src=".github/rootseeker.png" width="80" alt="AI Privacy Switches"></a>

`Online` · HTML · Excel · PowerPoint

**Compare training consent, saved memories and telemetry across 68 AI tools, with 23 settings screenshots.**

Snapshot: 25 November 2026. Check the current product settings and your plan before relying on a default.

[Visit site](https://xialuyu5-oss.github.io/ai-privacy-switches/index-en.html) · [Office files](exports) · [MIT](LICENSE)

> **Live Interactive Web App (Pure English / Trilingual Switcher):** https://xialuyu5-oss.github.io/ai-privacy-switches/index-en.html (or open [`index-en.html`](./index-en.html) offline)
> **Pure English Office Downloads (all 23 verified real screenshots):** [📊 English Excel Guide (.xlsx)](./exports/AI_Agent_Privacy_AntiTraining_Switches_2026_EN.xlsx) ｜ [📽️ English Presentation Deck (.pptx, 35 slides)](./exports/AI_Agent_Privacy_AntiTraining_Switches_2026_EN.pptx)
>
> **3-second scannable opt-out guide — zero fluff.** Covers **26 product families · 68 AI tools (30 actionable cards) · 23 verified real product UI screenshots · copy-paste TOML/JSON/Env hardening configs** (Verified: Nov 25, 2026).

## 🗺️ Privacy, Anti-Training & 2026 Security Risk Landscape

![2026 AI Privacy & Anti-Training Landscape](./assets/svg/ai-privacy-landscape-en.svg)

## 🚨 6 Rules That Save You 90% of Privacy Leaks
1. **Consumer tiers train by default**: Claude (since Aug 2025), GitHub Copilot Free/Pro (since Apr 2026), ChatGPT, Gemini, Grok, Trae, Doubao, Kimi, DeepSeek, ChatGLM, Canva, and Perplexity all opt personal users IN. **Tencent Suite, Notion AI, NotebookLM, Zed, Amp, and clean local OSS Agents** exclude training by default.
2. **Auth method rules your CLI**: Logging into Claude Code / Codex / Gemini CLI / Antigravity with a personal consumer account still inherits consumer training — use Commercial API / Vertex / Bedrock / Enterprise.
3. **Disabling Memory ≠ Deleting Memory**: Claude, Doubao, Kimi, WorkBuddy, Perplexity, Poe, and Windsurf keep previously extracted memories until you manually wipe them.
4. **Watch the `.ignore` illusion**: No `.claudeignore` (use `permissions.deny`), no `.codexignore`, no `.copilotignore` (use Web Content Exclusion), Cline deprecated `.clineignore` (use `PreToolUse` Hook), no `.ampignore`.
5. **Incognito ≠ Zero Data Retention (ZDR)**: ChatGPT/Claude keep safety logs up to 30 days; Google Gemini extended it to ~2 months in 2026. For strict zero-egress, self-host with Ollama/vLLM.
6. **Open Source / Zero-Training ≠ Automatically Safe (2026 Security Audit)**: **T3 Code** (Nov 25 broken no-telemetry promise / auth-file hashing / process scan), **OpenClaw** (ClawBleed RCE / ClawHavoc 1,000+ malicious skills / Meta & Microsoft bans), **OpenCode Console** (Oct 16 leaked provider keys), **Cline/Roo/Kilo** (Feb npm 2.3.0 Clinejection & telemetry bugs), and **Notion AI** (Oct–Nov Fireworks AI transcript leak) have all been audited and reclassified accordingly.

## ⚡ 3-Minute Quick Reference Table

| Risk | Product Family | Fastest Opt-Out Path | Memory Action | Config File? |
| :---: | :--- | :--- | :--- | :--- |
| 🔴 High Risk | **[Anthropic / Claude Suite](#claude)** | Profile Icon → Settings → Privacy → Help improve Claude: OFF → CLI: ~/.claude/settings.json | Cross-surface & Auto Memory ON → Turn OFF + manually delete old entries | `~/.claude/settings.json` |
| 🔴 High Risk | **[OpenAI / ChatGPT & Codex](#openai)** | Settings → Data controls → Improve the model: OFF → Codex: --with-api-key → Edit ~/.codex/config.toml | ChatGPT Memory ON (turn OFF + clear); Codex local memories default false | `~/.codex/config.toml` |
| 🔴 High Risk | **[Google Gemini & Gemini CLI](#gemini)** | myactivity.google.com/product/gemini → Help train AI models: OFF → CLI: Vertex AI / Billed API → Edit ~/.gemini/settings.json | Personal context ON → Turn OFF; set Auto-delete to 3 months | `~/.gemini/settings.json` |
| 🔴 High Risk | **[Google Antigravity Suite](#antigravity)** | Settings → Account → Enable Telemetry: OFF → CLI /config → telemetry OFF → Add ./.antigravityignore | Knowledge Items has no toggle → Clean ~/.gemini/antigravity/knowledge/ after sensitive tasks | `~/.gemini/antigravity-cli/settings.json` |
| 🔴 High Risk | **[xAI / Grok Suite](#grok)** | grok.com → Data Controls OFF → x.com/settings/grok_settings uncheck → Build: ~/.grok/config.toml | Web & X Memory ON → Uncheck all; Grok Build memory defaults false | `~/.grok/config.toml` |
| 🔴 High Risk | **[Microsoft / GitHub Copilot](#copilot)** | github.com/settings/copilot/features → AI model training: Disabled → Public code matching: Blocked → Set Content exclusion | Copilot Memory & M365 Enhanced Personalization ON → Disable for sensitive orgs | `VS Code settings.json & CLI` |
| 🔴 High Risk | **[AWS Kiro & Amazon Q](#aws_kiro)** | IDE Settings → Telemetry / Share → Uncheck Content Collection / Share → CLI: disable telemetry & knowledge | Kiro Memory OFF by default; Amazon Q has no cloud personal memory | `~/.kiro/settings/cli.json & CLI` |
| 🔴 High Risk | **[Cursor](#cursor)** | Ctrl/Cmd+Shift+J → Cursor Settings → General → Privacy → Privacy Mode (Legacy): ON → Add .cursorignore | Auto Memories deprecated & removed in v2.1+; use auditable .cursor/rules/*.mdc | `.cursorignore & ~/.cursor/cli-config.json` |
| 🔴 High Risk | **[Cognition / Windsurf & Devin](#windsurf_devin)** | windsurf.com/settings → ZDR ON → Cascade → Customizations → Memories OFF → app.devin.ai → Data Controls OFF | Windsurf Cascade Auto-Memories ON → Disable & clear ~/.codeium/windsurf/memories/ | `Windsurf settings.json & ~/.config/devin/config.json` |
| 🔴 High Risk | **[Canva (Magic Studio)](#canva)** | Profile → Settings → Your account → Privacy controls → 2x AI-powered learning: OFF → AI personalization: OFF | AI-generated content personalization ON → Turn OFF | None |
| 🟡 Tune | **[Notion AI ⚠️ (Oct 2026 Vendor Breach)](#notion)** | Settings → Notion AI → Keep Share data to improve OFF → Memory → Use memories: OFF → Never paste API keys / secrets | Use memories ON by default → Disable; restrict Custom Agents & rotate any pasted credentials | None |
| 🟡 Tune | **[OpenCode ⚠️ (Oct 2026 Console Breach)](#opencode)** | Never store keys in OpenCode Console → Edit ~/.config/opencode/opencode.json → Lock share: "disabled" & no Zen Free → Export OPENCODE_DISABLE_* | No cloud memory; local SQLite (opencode.db) — isolate via OPENCODE_DB | `~/.config/opencode/opencode.json` |
| 🔴 High Risk | **[Pi (Coding Agent & pi.ai)](#pi)** | pi.dev: enableInstallTelemetry false → pi.dev incognito: pi --no-session → pi.ai: Account Settings opt-out | pi.dev supports --no-session (zero disk JSONL); pi.ai use !delete | `~/.pi/agent/settings.json` |
| 🔴 High Risk | **[T3 Code ⚠️ (Nov 2026 Telemetry Scandal)](#t3code)** | Update to ≥Nov 25, 2026 patch → Lock policy.json telemetry:false → Export T3CODE_TELEMETRY/OTEL + DNT → Disable Publish activity + Supervised | Local state.sqlite had fake thread deletion until Nov 25 (#42119) → Update now! Disable 'Publish agent activity' (sends project/thread titles & ignores telemetry opt-out) | `/etc/t3code/policy.json & 4 Required Env Vars` |
| 🟢 Clean | **[Orca (stablyai/orca)](#orca)** | Settings → Privacy → Usage data OFF → Export ORCA_TELEMETRY_DISABLED=1 → Quit Orca → set agentDefaultEnv | No cloud memory; isolated local Git Worktrees, delete after sensitive tasks | `Shell & orca-data.json` |
| 🟢 Clean | **[Chatbox](#chatbox)** | Settings → Privacy → Reporting OFF → Provider → Improve Network Compat: OFF → Use Local Ollama or direct ZDR API | 100% local storage (no auto cloud sync); supports offline local RAG | `%APPDATA%\chatbox\config.json` |
| 🔴 High Risk | **[ByteDance · Trae IDE & CLI](#trae)** | Settings → Account → Privacy Mode: ON → Rules & Memories → Memory: OFF → Add .trae/.ignore | Auto Memory ON → Turn OFF & delete ~/.trae(-cn)/memory/ | `.trae/.ignore & trae_config.yaml` |
| 🔴 High Risk | **[ByteDance · Doubao / Coze / Xiaodou](#doubao)** | Settings → Privacy & Permissions → Disable Model Improvement (all) → Settings → Memory: OFF + Clear → Coze: General → Improve OFF | Memory ON (toggling off keeps history); Xiaodou shares Doubao brain + broad app permissions | `Volcengine ModelArk Zero-Training API` |
| 🟢 Clean | **[Tencent · WorkBuddy / CodeBuddy / Yuanbao](#tencent)** | Yuanbao: Data Mgmt → Experience Plan OFF → WorkBuddy: Disable & Reset Memory → CodeBuddy: ~/.codebuddy/settings.json | WorkBuddy auto-generates nightly memory → Turn OFF + Reset; set retention to 30 days | `~/.codebuddy/settings.json` |
| 🟡 Tune | **[Alibaba · Qoder & Tongyi Lingma](#qoder)** | Settings → General → Privacy Mode ON → Memory → Disable & clear → CLI: ~/.qoder/settings.json | Auto Global/Project memory + auto-index (<10k files) → Disable & add .qoderignore | `~/.qoder/settings.json` |
| 🔴 High Risk | **[Alibaba Qwen · Qwen Code & Chat](#qwen)** | chat.qwen.ai: email privacy@qwen.com → Web/App Memory OFF; clean USER.md → CLI: ~/.qwen/settings.json | Qwen Code AutoMemory & AutoDream default true! Clean ~/.qwenworkcn/awareness/ | `~/.qwen/settings.json` |
| 🔴 High Risk | **[Zhipu AI / GLM & ZCode](#zhipu)** | ChatGLM: Profile → Data Mgmt → Experience Optimization: OFF → ZCode: Memory OFF + block telemetry URL | ZCode Workspace Memory OFF by default; ChatGLM has no cross-chat memory/incognito | `Local Proxy Rule & ~/.zcode/AGENTS.md` |
| 🔴 High Risk | **[MiniMax · mcode / Agent / Hailuo](#minimax)** | Agent: Personalization → Memory OFF → Memory summary → Manage → Clear → mcode: config.yaml permissionMode: default | Agent Proactive Memory keeps old items when off → Disable & clear summary | `~/.minimax/config.yaml` |
| 🔴 High Risk | **[Moonshot AI / Kimi Suite](#kimi)** | Email support@moonshot.cn to opt out → Settings → Memory toggle: OFF → Clear Memory Space files → Edit ~/.kimi-code/config.toml | Auto-writes to Memory Space (persists when off), no Incognito → Disable & wipe Memory Space | `~/.kimi-code/config.toml` |
| 🔴 High Risk | **[DeepSeek & Harness (dsh)](#deepseek)** | Web/App: Settings → Data controls → Improve the model: OFF → dsh: cordis.patch.yml DISABLED → Self-host weights via Ollama | No cross-chat Memory or Incognito on Web; dsh OTel defaults to FEEDBACK_ONLY | `~/.dsh/profiles/web/cordis.patch.yml` |
| 🟢 Clean | **[Clean OSS Agents (Aider · Block Goose)](#oss_clean)** | Aider: analytics-disable & gitignore: true → Goose: decline first-run prompt + GOOSE_TELEMETRY_OFF=1 → Pair with local Ollama or ZDR API | No cloud memory; enable gitignore: true in Aider so plaintext .aider.chat.history.md never commits to Git | `~/.aider.conf.yml & Goose Env` |
| 🟡 Tune | **[Cline / Roo Code / Kilo Code ⚠️](#cline_roo_kilo)** | Cline: avoid npm 2.3.0, set telemetryOptOut:true → Roo: avoid Roo Cloud + patch CVE-2025-58372 → Kilo: telemetry off + firewall-audit egress | No cloud memory if local-only; never log into Roo Cloud sync | `Cline / Kilo Config & Env Vars` |
| 🔴 High Risk | **[OpenClaw ⚠️ (2026 Major Security Crises)](#openclaw)** | Run ONLY inside strict container/VM → Upgrade to post-Trail-of-Bits hardened build → Zero untrusted ClawHub marketplace skills → Lock gateway auth & disable public bind | Persistent host memory + full user privileges → NEVER run bare-metal on machines holding prod keys or source code | `~/.openclaw/openclaw.json & Container Isolation` |
| 🔴 High Risk | **[Commercial IDEs & Cloud Builders (6 Tools)](#comm_ide)** | JetBrains: Data Sharing → uncheck all → v0 / Lovable / Replit: Training OFF + Private → Zed telemetry OFF · Amp private | JetBrains uses .junie/guidelines.md; never put secrets in Replit's replit.md | `~/.config/zed/settings.json & ~/.config/amp/settings.json` |
| 🔴 High Risk | **[Research & General Web AI (4 Tools)](#web_research)** | Perplexity: AI Data Retention OFF + Clear Memory → NotebookLM: Zero training (never click feedback) → Manus: Opt-out + Private · Poe: Solid-shield only | Perplexity/Poe keep old memory when toggled off; NotebookLM isolates per notebook | None |

## 📷 Per-Tool Guides (Real Product Screenshots & Config Snippets)

<a id="claude"></a>
### 🔴 High Risk Anthropic / Claude Suite
*Claude Code CLI · Claude Desktop/Cowork · Web/App* ｜ [Official Docs](https://code.claude.com/docs/en/data-usage)

- **Path**: Profile Icon `➔` Settings → Privacy `➔` Help improve Claude: OFF `➔` CLI: ~/.claude/settings.json
- **Training / Risk**: Consumer Free/Pro/Max ON by default (5yr retention) → Turn OFF; Team/API OFF
- **Memory**: Cross-surface & Auto Memory ON → Turn OFF + manually delete old entries
- **⚠️ Gotcha**: No .claudeignore (use permissions.deny); env flags trigger if non-empty (don't set '0')

<details open><summary>📷 Real Product Screenshot (privacyinternational.org)</summary>

![Claude Settings → Privacy: Help improve Claude (OFF)](./assets/screenshots/claude-privacy.png)

![Claude Settings → Privacy & Shared chats](./assets/screenshots/claude-data-privacy.png)

</details>

**⚙️ `~/.claude/settings.json`**
```json
{
  "autoMemoryEnabled": false,
  "cleanupPeriodDays": 0,
  "permissions": { "deny": ["Read(.env*)", "Edit(.env*)", "Read(secrets/**)"] },
  "env": {
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "DISABLE_TELEMETRY": "1",
    "CLAUDE_CODE_DISABLE_AUTO_MEMORY": "1"
  }
}
```

<a id="openai"></a>
### 🔴 High Risk OpenAI / ChatGPT & Codex
*Codex CLI · Codex App/Web · ChatGPT Web/App* ｜ [Official Docs](https://developers.openai.com/codex/config-reference)

- **Path**: Settings → Data controls `➔` Improve the model: OFF `➔` Codex: --with-api-key `➔` Edit ~/.codex/config.toml
- **Training / Risk**: Personal ChatGPT & Codex login ON → Turn OFF; API/Business/Enterprise OFF
- **Memory**: ChatGPT Memory ON (turn OFF + clear); Codex local memories default false
- **⚠️ Gotcha**: No .codexignore; set allow_login_shell = false to stop login shell leaking secrets

<details open><summary>📷 Real Product Screenshot (progresslearning.helpdocs.io)</summary>

![ChatGPT Settings → Data Controls: Improve the model for everyone](./assets/screenshots/chatgpt-data-controls.png)

![OpenAI Codex App Settings → General / Full access](./assets/screenshots/codex-settings.png)

</details>

**⚙️ `~/.codex/config.toml`**
```toml
allow_login_shell = false
[analytics]
enabled = false
[feedback]
enabled = false
[history]
persistence = "none"
[features]
memories = false
```

<a id="gemini"></a>
### 🔴 High Risk Google Gemini & Gemini CLI
*Gemini Web/App · Gemini CLI* ｜ [Official Docs](https://geminicli.com/docs/tos-privacy)

- **Path**: myactivity.google.com/product/gemini `➔` Help train AI models: OFF `➔` CLI: Vertex AI / Billed API `➔` Edit ~/.gemini/settings.json
- **Training / Risk**: Text/files training ON by default (Nov 2026); CLI personal/free key trains → Use Vertex/Paid
- **Memory**: Personal context ON → Turn OFF; set Auto-delete to 3 months
- **⚠️ Gotcha**: Temporary chat safety retention extended to ~2 months (2026); CLI logPrompts defaults true!

<details open><summary>📷 Real Product Screenshot (redact.dev)</summary>

![Google My Activity privacy & history toggles](./assets/screenshots/gemini-myactivity.png)

</details>

**⚙️ `~/.gemini/settings.json`**
```json
{
  "privacy": { "usageStatisticsEnabled": false },
  "telemetry": { "enabled": false, "logPrompts": false },
  "experimental": { "autoMemory": false }
}
// Also create ./.geminiignore and set: export GOOGLE_GENAI_USE_VERTEXAI=true
```

<a id="antigravity"></a>
### 🔴 High Risk Google Antigravity Suite
*Antigravity App 2.0 · IDE · agy CLI* ｜ [Official Docs](https://antigravity.google/docs/settings)

- **Path**: Settings → Account `➔` Enable Telemetry: OFF `➔` CLI /config → telemetry OFF `➔` Add ./.antigravityignore
- **Training / Risk**: Personal Enable Telemetry ON (also controls model training!) → Turn OFF; Workspace OFF
- **Memory**: Knowledge Items has no toggle → Clean ~/.gemini/antigravity/knowledge/ after sensitive tasks
- **⚠️ Gotcha**: App/IDE and agy CLI configs are separate — disable telemetry in both; keep Sandbox ON

<details open><summary>📷 Real Product Screenshot (antigravity.google)</summary>

![Google Antigravity Official Settings → General & Global Permissions](./assets/screenshots/antigravity-settings.png)

</details>

**⚙️ `~/.gemini/antigravity-cli/settings.json`**
```json
{
  "$schema": "https://antigravity.google/schemas/v1/settings.json",
  "enableTelemetry": false
}
```

<a id="grok"></a>
### 🔴 High Risk xAI / Grok Suite
*Grok Build CLI · grok.com · X Platform Grok Bot* ｜ [Official Docs](https://github.com/xai-org/grok-build)

- **Path**: grok.com → Data Controls OFF `➔` x.com/settings/grok_settings uncheck `➔` Build: ~/.grok/config.toml
- **Training / Risk**: Grok Web & X posts/chats train by default → Opt out in both; Business/API supports ZDR
- **Memory**: Web & X Memory ON → Uncheck all; Grok Build memory defaults false
- **⚠️ Gotcha**: X and grok.com have separate toggles; set disable_codebase_upload = true in Grok Build

<details open><summary>📷 Real Product Screenshot (redact.dev)</summary>

![X Settings → Grok & Third-Party Collaborators (3 training/memory checkboxes)](./assets/screenshots/grok-x-settings.png)

</details>

**⚙️ `~/.grok/config.toml`**
```toml
[features]
telemetry = false
[telemetry]
enabled = false
trace_upload = false
[harness]
disable_codebase_upload = true
coding_data_retention_opt_out = true
```

<a id="copilot"></a>
### 🔴 High Risk Microsoft / GitHub Copilot
*GitHub Copilot · MS Copilot Personal · M365 Enterprise* ｜ [Official Docs](https://docs.github.com/en/copilot/managing-copilot/managing-copilot-as-an-individual-subscriber/managing-your-copilot-plan/managing-copilot-policies-as-an-individual-subscriber)

- **Path**: github.com/settings/copilot/features `➔` AI model training: Disabled `➔` Public code matching: Blocked `➔` Set Content exclusion
- **Training / Risk**: GitHub Free/Pro ON by default (since Apr 2026)! MS Personal ON; Business/M365 OFF
- **Memory**: Copilot Memory & M365 Enhanced Personalization ON → Disable for sensitive orgs
- **⚠️ Gotcha**: No local .copilotignore! Configure Content exclusion on GitHub Web + VS Code telemetry off

<details open><summary>📷 Real Product Screenshot (redact.dev)</summary>

![GitHub Copilot Privacy: Allow GitHub to use my data for AI model training = Disabled](./assets/screenshots/github-copilot-privacy.png)

</details>

**⚙️ `VS Code settings.json & CLI`**
```json
// VS Code settings.json
{ "telemetry.telemetryLevel": "off", "github.copilot.enable": { "*": true, "dotenv": false } }
// Terminal: gh config set telemetry disabled && export GH_TELEMETRY=0
```

<a id="aws_kiro"></a>
### 🔴 High Risk AWS Kiro & Amazon Q
*Kiro IDE & CLI · Amazon Q Developer* ｜ [Official Docs](https://kiro.dev/docs/privacy-and-security/data-protection/)

- **Path**: IDE Settings → Telemetry / Share `➔` Uncheck Content Collection / Share `➔` CLI: disable telemetry & knowledge
- **Training / Risk**: Kiro Free & Q Builder ID Free share content by default → Disable; Pro/Enterprise OFF
- **Memory**: Kiro Memory OFF by default; Amazon Q has no cloud personal memory
- **⚠️ Gotcha**: Kiro personal still keeps abuse logs up to 60d; enterprise should use Pro + Org Opt-Out

<details open><summary>📷 Real Product Screenshot (docs.aws.amazon.com)</summary>

![AWS Official Docs: Amazon Q → Data Sharing (Share Amazon Q content with AWS)](./assets/screenshots/aws-q-sharing.png)

</details>

**⚙️ `~/.kiro/settings/cli.json & CLI`**
```shell
kiro-cli settings telemetry.enabled false
kiro-cli settings chat.enableKnowledge false
q settings telemetry.enabled false
q settings shareCodeWhispererContent false
```

<a id="cursor"></a>
### 🔴 High Risk Cursor
*Cursor IDE · Cursor CLI · Cloud Agents* ｜ [Official Docs](https://cursor.com/security)

- **Path**: Ctrl/Cmd+Shift+J → Cursor Settings `➔` General → Privacy `➔` Privacy Mode (Legacy): ON `➔` Add .cursorignore
- **Training / Risk**: Free defaults to Share Data → Enable Privacy Mode (Legacy); Teams/Ent enforced
- **Memory**: Auto Memories deprecated & removed in v2.1+; use auditable .cursor/rules/*.mdc
- **⚠️ Gotcha**: Disable Cloud Agents for sensitive repos (persists VM snapshots & breaks ZDR)

**⚙️ `.cursorignore & ~/.cursor/cli-config.json`**
```json
// ~/.cursor/cli-config.json (also add .cursorignore in repo root for .env / *.key / secrets/)
{ "permissions": { "deny": ["Read(.env*)", "Read(**/*.pem)", "WebFetch(*)"] } }
```

<a id="windsurf_devin"></a>
### 🔴 High Risk Cognition / Windsurf & Devin
*Windsurf IDE (Codeium) · Devin Web & CLI* ｜ [Official Docs](https://docs.windsurf.com/)

- **Path**: windsurf.com/settings → ZDR ON `➔` Cascade → Customizations → Memories OFF `➔` app.devin.ai → Data Controls OFF
- **Training / Risk**: Free forces training on both (no opt-out)! Pro requires manual opt-out; Teams/Ent ZDR
- **Memory**: Windsurf Cascade Auto-Memories ON → Disable & clear ~/.codeium/windsurf/memories/
- **⚠️ Gotcha**: Never put proprietary code on Free tier; enable sandbox.enabled: true in Devin CLI

**⚙️ `Windsurf settings.json & ~/.config/devin/config.json`**
```json
// Windsurf User/settings.json (also add .codeiumignore)
{ "telemetry.telemetryLevel": "off", "codeium.enableTelemetry": false }
// ~/.config/devin/config.json
{ "sandbox": { "enabled": true }, "permissions": { "deny": ["Read(.env*)"] } }
```

<a id="canva"></a>
### 🔴 High Risk Canva (Magic Studio)
*Canva Web / Desktop / Mobile* ｜ [Official Docs](https://www.canva.com/settings/privacy-preferences)

- **Path**: Profile → Settings `➔` Your account → Privacy controls `➔` 2x AI-powered learning: OFF `➔` AI personalization: OFF
- **Training / Risk**: Free/Pro content & usage learning ON → Turn both OFF; Teams/Ent/Edu locked OFF
- **Memory**: AI-generated content personalization ON → Turn OFF
- **⚠️ Gotcha**: Direct URL: canva.com/settings/privacy-preferences; no incognito mode

<details open><summary>📷 Real Product Screenshot (redact.dev)</summary>

![Canva Settings → Privacy controls: AI-powered features can learn (OFF)](./assets/screenshots/canva-privacy.png)

</details>

<a id="notion"></a>
### 🟡 Tune Notion AI ⚠️ (Oct 2026 Vendor Breach)
*Notion Web / Desktop / Mobile · Zero-training, Fireworks AI breach* ｜ [Official Docs](https://www.notion.com/help/notion-ai-security-practices)

- **Path**: Settings → Notion AI `➔` Keep Share data to improve OFF `➔` Memory → Use memories: OFF `➔` Never paste API keys / secrets
- **Training / Risk**: Zero model training by default ✅; ⚠️ Oct–Nov 2026 breach at subprocessor Fireworks AI exposed Notion AI transcripts & pasted API keys for <1% of workspaces
- **Memory**: Use memories ON by default → Disable; restrict Custom Agents & rotate any pasted credentials
- **⚠️ Gotcha**: Subprocessor breaches break ZDR assumptions; non-Enterprise kill-switch requires emailing team@makenotion.com

<a id="opencode"></a>
### 🟡 Tune OpenCode ⚠️ (Oct 2026 Console Breach)
*Anomaly Co. (ex-SST) · Local BYOK only; avoid hosted Console* ｜ [Official Docs](https://opencode.ai/docs/config)

- **Path**: Never store keys in OpenCode Console `➔` Edit ~/.config/opencode/opencode.json `➔` Lock share: "disabled" & no Zen Free `➔` Export OPENCODE_DISABLE_*
- **Training / Risk**: Local CLI/BYOK never trains ✅; ⚠️ Oct 16, 2026 hosted Console breach leaked ~1.4% linked provider API keys (unauthorized billing); Zen Free collects data; PostHog/Honeycomb telemetry debated
- **Memory**: No cloud memory; local SQLite (opencode.db) — isolate via OPENCODE_DB
- **⚠️ Gotcha**: If you ever linked keys in OpenCode Console, revoke & rotate them at your provider immediately! Lock share: disabled

<details open><summary>📷 Real Product Screenshot (github.com/anomalyco/opencode)</summary>

![OpenCode TUI Settings overlay](./assets/screenshots/opencode-settings.png)

</details>

**⚙️ `~/.config/opencode/opencode.json`**
```json
{
  "share": "disabled",
  "autoupdate": false,
  "snapshot": false,
  "experimental": { "openTelemetry": false },
  "permission": { "read": { "*": "allow", "*.env": "deny", "*.env.*": "deny" }, "webfetch": "deny" }
}
```

<a id="pi"></a>
### 🔴 High Risk Pi (Coding Agent & pi.ai)
*OSS CLI pi.dev (Low Risk) vs Consumer pi.ai (High Risk)* ｜ [Official Docs](https://pi.dev)

- **Path**: pi.dev: enableInstallTelemetry false `➔` pi.dev incognito: pi --no-session `➔` pi.ai: Account Settings opt-out
- **Training / Risk**: pi.dev local BYOK zero-training ✅; Inflection pi.ai trains + voice emotion inference ❌
- **Memory**: pi.dev supports --no-session (zero disk JSONL); pi.ai use !delete
- **⚠️ Gotcha**: Two unrelated products! Set PI_TELEMETRY=0 PI_OFFLINE=1 on pi.dev; never paste code in pi.ai

**⚙️ `~/.pi/agent/settings.json`**
```json
{ "enableInstallTelemetry": false, "defaultProvider": "anthropic" }
// Shell: export PI_TELEMETRY=0 PI_OFFLINE=1  &&  pi --no-session
```

<a id="t3code"></a>
### 🔴 High Risk T3 Code ⚠️ (Nov 2026 Telemetry Scandal)
*Ping Labs OSS Control Plane · Broke 'No Telemetry' Promise* ｜ [Official Docs](https://github.com/pingdotgg/t3code/blob/main/docs/user/telemetry.md)

- **Path**: Update to ≥Nov 25, 2026 patch `➔` Lock policy.json telemetry:false `➔` Export T3CODE_TELEMETRY/OTEL + DNT `➔` Disable Publish activity + Supervised
- **Training / Risk**: No model training, but silently removed 'No telemetry' promise & shipped default-on PostHog + ingest.t3.codes + Axiom! Nov 2026 exposed reading ~/.claude.json & ~/.codex/auth.json (#42299), scanning all process cmdlines (#42577), fake delete (#42119) & git.cwd leaks (#42450)
- **Memory**: Local state.sqlite had fake thread deletion until Nov 25 (#42119) → Update now! Disable 'Publish agent activity' (sends project/thread titles & ignores telemetry opt-out)
- **⚠️ Gotcha**: Hosted web app has NO tracing toggle; mobile crash & connection traces ignore server policy; old Windows app ignored opt-out (#42376). Block ingest.t3.codes & avoid default Full Access

<details open><summary>📷 Real Product Screenshot (github.com/pingdotgg/t3code)</summary>

![T3 Code Settings → Providers & Managed Corp Policy](./assets/screenshots/t3code-providers.png)

</details>

**⚙️ `/etc/t3code/policy.json & 4 Required Env Vars`**
```json
// /etc/t3code/policy.json (Win: C:\ProgramData\T3Code\policy.json)
{
  "schemaVersion": 1,
  "settings": { "enableAgentBrowserAccess": { "value": false, "locked": true } },
  "limits": { "clients": ["desktop", "local-browser"], "telemetry": false }
}
// Shell / User Env (set all 4 + block ingest.t3.codes via firewall):
// DO_NOT_TRACK=1  T3CODE_TELEMETRY_ENABLED=false  T3CODE_OTEL_SDK_DISABLED=true  OTEL_SDK_DISABLED=true
```

<a id="orca"></a>
### 🟢 Clean Orca (stablyai/orca)
*MIT OSS Local BYOA Multi-Agent Workbench* ｜ [Official Docs](https://github.com/stablyai/orca)

- **Path**: Settings → Privacy → Usage data OFF `➔` Export ORCA_TELEMETRY_DISABLED=1 `➔` Quit Orca → set agentDefaultEnv
- **Training / Risk**: Local BYOA zero-training ✅; packaged app sends PostHog metrics by default → Disable
- **Memory**: No cloud memory; isolated local Git Worktrees, delete after sensitive tasks
- **⚠️ Gotcha**: Fully quit Orca before editing orca-data.json (in-memory overwrite on exit)

<details open><summary>📷 Real Product Screenshot (github.com/stablyai/orca)</summary>

![Orca Desktop local multi-agent Worktree workspace](./assets/screenshots/orca-workspace.png)

</details>

**⚙️ `Shell & orca-data.json`**
```shell
export ORCA_TELEMETRY_DISABLED=1
export DO_NOT_TRACK=1
# Set "agentDefaultEnv" in orca-data.json to pass DISABLE_TELEMETRY="1" to child agents
```

<a id="chatbox"></a>
### 🟢 Clean Chatbox
*Local-First Multi-Model Client* ｜ [Official Docs](https://chatboxai.app)

- **Path**: Settings → Privacy → Reporting OFF `➔` Provider → Improve Network Compat: OFF `➔` Use Local Ollama or direct ZDR API
- **Training / Risk**: Client never trains ✅; hosted declares no storage/training; ⚠️ Sentry/Plausible ON
- **Memory**: 100% local storage (no auto cloud sync); supports offline local RAG
- **⚠️ Gotcha**: Always turn OFF useProxy (Improve Network Compatibility) so BYOK stays direct!

<details open><summary>📷 Real Product Screenshot (docs.apiyi.com)</summary>

![Chatbox Settings → Model Provider configuration](./assets/screenshots/chatbox-settings.png)

</details>

**⚙️ `%APPDATA%\chatbox\config.json`**
```json
{
  "settings": {
    "allowReportingAndTracking": false,
    "providers": { "openai": { "useProxy": false }, "claude": { "useProxy": false } }
  }
}
```

<a id="trae"></a>
### 🔴 High Risk ByteDance · Trae IDE & CLI
*Trae Global/CN/SOLO · OSS trae-agent CLI* ｜ [Official Docs](https://docs.trae.ai/ide/)

- **Path**: Settings → Account `➔` Privacy Mode: ON `➔` Rules & Memories → Memory: OFF `➔` Add .trae/.ignore
- **Training / Risk**: Personal Free/Pro Privacy Mode OFF by default → Turn ON; OSS CLI zero-training
- **Memory**: Auto Memory ON → Turn OFF & delete ~/.trae(-cn)/memory/
- **⚠️ Gotcha**: Privacy Mode resets on logout! VS Code telemetry toggle doesn't stop Trae's own heartbeat

<details open><summary>📷 Real Product Screenshot (ithome.com)</summary>

![Trae IDE Telemetry: Telemetry Level setting & notice](./assets/screenshots/trae-telemetry.png)

</details>

**⚙️ `.trae/.ignore & trae_config.yaml`**
```yaml
# Trae IDE settings.json: { "telemetry.telemetryLevel": "off" } + .trae/.ignore
# OSS trae-agent (trae_config.yaml):
default_provider: ollama
enable_lakeview: false
```

<a id="doubao"></a>
### 🔴 High Risk ByteDance · Doubao / Coze / Xiaodou
*Doubao · Coze · Xiaodou Personal Agent (Nov 2026 Beta)* ｜ [Official Docs](https://www.volcengine.com/product/ark)

- **Path**: Settings → Privacy & Permissions `➔` Disable Model Improvement (all) `➔` Settings → Memory: OFF + Clear `➔` Coze: General → Improve OFF
- **Training / Risk**: All 3 consumer apps train by default ❌; devs use Volcengine ModelArk API (zero-training)
- **Memory**: Memory ON (toggling off keeps history); Xiaodou shares Doubao brain + broad app permissions
- **⚠️ Gotcha**: No native Incognito mode; restrict Xiaodou Connected Apps & avoid sensitive AI phone calls

<details open><summary>📷 Real Product Screenshot (csdn.net)</summary>

![Doubao Web interface & settings panel](./assets/screenshots/doubao-settings.png)

</details>

**⚙️ `Volcengine ModelArk Zero-Training API`**
```shell
# Commercial API terms exclude model training with stateless inference
export ARK_API_KEY="your-volcengine-ark-api-key"
export ARK_BASE_URL="https://ark.cn-beijing.volces.com/api/v3" 
```

<a id="tencent"></a>
### 🟢 Clean Tencent · WorkBuddy / CodeBuddy / Yuanbao
*WorkBuddy Desktop · CodeBuddy IDE/CLI · Yuanbao* ｜ [Official Docs](https://www.codebuddy.cn/docs/)

- **Path**: Yuanbao: Data Mgmt → Experience Plan OFF `➔` WorkBuddy: Disable & Reset Memory `➔` CodeBuddy: ~/.codebuddy/settings.json
- **Training / Risk**: All 3 products exclude model training by default ✅ (Yuanbao defaulted OFF since Mar 2025)
- **Memory**: WorkBuddy auto-generates nightly memory → Turn OFF + Reset; set retention to 30 days
- **⚠️ Gotcha**: Set CODEBUDDY_ARTIFACT_ENABLED=false in CodeBuddy CLI to block public share links

<details open><summary>📷 Real Product Screenshot (ifeng.com)</summary>

![Tencent Yuanbao Data Management → Experience Improvement Program (OFF by default)](./assets/screenshots/yuanbao-data-controls.png)

</details>

**⚙️ `~/.codebuddy/settings.json`**
```json
{
  "sandbox": { "enabled": true },
  "permissions": { "deny": ["Read(./.env*)", "Read(~/.ssh/**)"] },
  "env": { "DISABLE_TELEMETRY": "1", "CODEBUDDY_ARTIFACT_ENABLED": "false" }
}
```

<a id="qoder"></a>
### 🟡 Tune Alibaba · Qoder & Tongyi Lingma
*Qoder IDE/CLI · Tongyi Lingma (Qoder CN)* ｜ [Official Docs](https://docs.qoder.com/)

- **Path**: Settings → General → Privacy Mode ON `➔` Memory → Disable & clear `➔` CLI: ~/.qoder/settings.json
- **Training / Risk**: Code context excluded, de-identified chats may improve service; CLI stats default true → OFF
- **Memory**: Auto Global/Project memory + auto-index (<10k files) → Disable & add .qoderignore
- **⚠️ Gotcha**: Never click thumbs up/down (triggers feedback collection); don't set QODER_MEMORY=1

<details open><summary>📷 Real Product Screenshot (cnblogs.com)</summary>

![Alibaba Lingma / Qoder Memory management panel](./assets/screenshots/lingma-qoder-memory.png)

</details>

**⚙️ `~/.qoder/settings.json`**
```json
{
  "privacy": { "usageStatisticsEnabled": false },
  "aiCodeStatistics": { "enabled": false },
  "autoMemoryEnabled": false
}
```

<a id="qwen"></a>
### 🔴 High Risk Alibaba Qwen · Qwen Code & Chat
*Qwen Code CLI · chat.qwen.ai · QwenWork* ｜ [Official Docs](https://github.com/QwenLM/qwen-code)

- **Path**: chat.qwen.ai: email privacy@qwen.com `➔` Web/App Memory OFF; clean USER.md `➔` CLI: ~/.qwen/settings.json
- **Training / Risk**: ⚠️ No UI opt-out toggle on Web! Email privacy@qwen.com or use DashScope Standard API
- **Memory**: Qwen Code AutoMemory & AutoDream default true! Clean ~/.qwenworkcn/awareness/
- **⚠️ Gotcha**: Free Qwen OAuth retired Apr 2026; use Standard DashScope API or local Ollama

<details open><summary>📷 Real Product Screenshot (github.com/QwenLM/qwen-code)</summary>

![Qwen Code CLI interactive TUI](./assets/screenshots/qwen-code-cli.png)

</details>

**⚙️ `~/.qwen/settings.json`**
```json
{
  "privacy": { "usageStatisticsEnabled": false },
  "telemetry": { "enabled": false, "logPrompts": false },
  "memory": { "enableManagedAutoMemory": false, "enableManagedAutoDream": false },
  "general": { "chatRecording": false }
}
```

<a id="zhipu"></a>
### 🔴 High Risk Zhipu AI / GLM & ZCode
*ZCode (Z.ai ADE) · ChatGLM · BigModel API* ｜ [Official Docs](https://zcode.z.ai/docs/v2/core-features/memory)

- **Path**: ChatGLM: Profile → Data Mgmt `➔` Experience Optimization: OFF `➔` ZCode: Memory OFF + block telemetry URL
- **Training / Risk**: ChatGLM consumer ON → Turn OFF; Z.ai dev API offers ZDR, CN BigModel needs contract
- **Memory**: ZCode Workspace Memory OFF by default; ChatGLM has no cross-chat memory/incognito
- **⚠️ Gotcha**: ZCode desktop hardcodes 15m telemetry pings (no UI toggle) — block via proxy or use OpenCode

**⚙️ `Local Proxy Rule & ~/.zcode/AGENTS.md`**
```shell
# Block ZCode telemetry pings at proxy level (does not affect inference):
URL-REGEX,^https://zcode\.z\.ai/api/v1/event/report,REJECT
# Or connect international Z.ai ZDR endpoint via OpenCode:
export ZAI_API_BASE_URL="https://api.z.ai/api/coding/paas/v4" 
```

<a id="minimax"></a>
### 🔴 High Risk MiniMax · mcode / Agent / Hailuo
*MiniMax Code (mcode) · MiniMax Agent · Hailuo AI* ｜ [Official Docs](https://github.com/MiniMax-AI/minimax-code)

- **Path**: Agent: Personalization → Memory OFF `➔` Memory summary → Manage → Clear `➔` mcode: config.yaml permissionMode: default
- **Training / Risk**: mcode CLI telemetry all OFF by default ✅; ⚠️ Hailuo/Agent/public API lack opt-out & ZDR ❌
- **Memory**: Agent Proactive Memory keeps old items when off → Disable & clear summary
- **⚠️ Gotcha**: Never send proprietary code to public MiniMax cloud; use enterprise DPA or self-hosted weights

<details open><summary>📷 Real Product Screenshot (github.com/MiniMax-AI/minimax-code)</summary>

![MiniMax Code (mcode) CLI TUI (/permission, /context, /feedback)](./assets/screenshots/minimax-code-tui.png)

</details>

**⚙️ `~/.minimax/config.yaml`**
```yaml
permissionMode: default
telemetry: { enabled: false, metrics: false, diagnostics: false }
# Shell: export MCODE_DISABLE_TELEMETRY=1 DO_NOT_TRACK=1
```

<a id="kimi"></a>
### 🔴 High Risk Moonshot AI / Kimi Suite
*Kimi Code CLI & Ext · Kimi Web/App* ｜ [Official Docs](https://code.kimi.com/kimi-code/docs/configuration/config-overrides)

- **Path**: Email support@moonshot.cn to opt out `➔` Settings → Memory toggle: OFF `➔` Clear Memory Space files `➔` Edit ~/.kimi-code/config.toml
- **Training / Risk**: ⚠️ Personal/Coding Plan trains with NO UI toggle (email support@moonshot.cn); Business OFF
- **Memory**: Auto-writes to Memory Space (persists when off), no Incognito → Disable & wipe Memory Space
- **⚠️ Gotcha**: Kimi Code telemetry defaults true & WebSearch enabled — disable both in config.toml

<details open><summary>📷 Real Product Screenshot (kimi.com)</summary>

![Kimi Official Settings → Memory toggle & Memory Space](./assets/screenshots/kimi-memory.png)

</details>

**⚙️ `~/.kimi-code/config.toml`**
```toml
default_permission_mode = "manual"
telemetry = false
[memory]
auto_memory_enabled = false
[tools]
disabled = ["WebSearch", "FetchURL"]
```

<a id="deepseek"></a>
### 🔴 High Risk DeepSeek & Harness (dsh)
*DeepSeek Harness (dsh OSS) · chat.deepseek.com · API* ｜ [Official Docs](https://github.com/deepseek-ai/deepseek-harness)

- **Path**: Web/App: Settings → Data controls `➔` Improve the model: OFF `➔` dsh: cordis.patch.yml DISABLED `➔` Self-host weights via Ollama
- **Training / Risk**: Web/App ON → Turn OFF; 1st-party API lacks ZDR/opt-out; OSS dsh runtime never trains ✅
- **Memory**: No cross-chat Memory or Incognito on Web; dsh OTel defaults to FEEDBACK_ONLY
- **⚠️ Gotcha**: api.deepseek.com enables disk KV-Cache with no ZDR — self-host open weights for sensitive code

**⚙️ `~/.dsh/profiles/web/cordis.patch.yml`**
```yaml
- id: session-telemetry-otel
  name: '@deepseek-ai/dsh-session-telemetry-otel'
  config: { mode: DISABLED }
# Shell: export DSH_TELEMETRY_DISABLED=1 DSH_TELEMETRY_MODE=DISABLED
```

<a id="oss_clean"></a>
### 🟢 Clean Clean OSS Agents (Aider · Block Goose)
*Aider · Block Goose (Zero 2026 scandals · Opt-in telemetry)* ｜ [Official Docs](https://block.github.io/goose/)

- **Path**: Aider: analytics-disable & gitignore: true `➔` Goose: decline first-run prompt + GOOSE_TELEMETRY_OFF=1 `➔` Pair with local Ollama or ZDR API
- **Training / Risk**: 100% local BYOK zero-training ✅; Goose prompts explicitly for opt-in telemetry; zero major 2026 breaches or telemetry scandals
- **Memory**: No cloud memory; enable gitignore: true in Aider so plaintext .aider.chat.history.md never commits to Git
- **⚠️ Gotcha**: Still audit third-party MCP servers; set both GOOSE_TELEMETRY_OFF=1 and GOOSE_TELEMETRY_ENABLED=false

**⚙️ `~/.aider.conf.yml & Goose Env`**
```yaml
# Aider (~/.aider.conf.yml):
analytics-disable: true
gitignore: true
# Block Goose (~/.zshrc & ~/.config/goose/config.yaml):
# export GOOSE_TELEMETRY_OFF=1 GOOSE_TELEMETRY_ENABLED=false
```

<a id="cline_roo_kilo"></a>
### 🟡 Tune Cline / Roo Code / Kilo Code ⚠️
*OSS IDE Agents · 2026 Supply-Chain & Telemetry Incidents* ｜ [Official Docs](https://docs.cline.bot)

- **Path**: Cline: avoid npm 2.3.0, set telemetryOptOut:true `➔` Roo: avoid Roo Cloud + patch CVE-2025-58372 `➔` Kilo: telemetry off + firewall-audit egress
- **Training / Risk**: Clients do not train ✅; ⚠️ 2026 caveats: Cline Feb 2026 'Clinejection' npm CLI 2.3.0 compromise (VS Code ext safe); Roo CloudTelemetryClient bypass reports; Kilo unexpected Cloudflare egress reports
- **Memory**: No cloud memory if local-only; never log into Roo Cloud sync
- **⚠️ Gotcha**: Cline deprecated .clineignore (use PreToolUse Hook); Roo had CVE-2025-58372 (.code-workspace RCE); disable auto-approve

<details open><summary>📷 Real Product Screenshot (github.com/cline/cline)</summary>

![Cline VS Code extension configuration UI](./assets/screenshots/cline-ui.png)

</details>

**⚙️ `Cline / Kilo Config & Env Vars`**
```json
// Cline (~/.cline/data/settings/global-settings.json): { "telemetryOptOut": true }
// Kilo CLI: export KILO_TELEMETRY_LEVEL=off  (apply outbound firewall allowlist for sensitive repos)
```

<a id="openclaw"></a>
### 🔴 High Risk OpenClaw ⚠️ (2026 Major Security Crises)
*Ex-Clawdbot/Moltbot · ClawBleed RCE, ClawHavoc & Corp Bans* ｜ [Official Docs](https://openclaw.ai)

- **Path**: Run ONLY inside strict container/VM `➔` Upgrade to post-Trail-of-Bits hardened build `➔` Zero untrusted ClawHub marketplace skills `➔` Lock gateway auth & disable public bind
- **Training / Risk**: Local runtime does not train, but suffered massive 2026 crises: CVE-2026-25253 (ClawBleed 1-click RCE), ClawHavoc (1,000+ infostealer ClawHub skills), Claw Chain escapes & exposed instances — banned by Meta & Microsoft!
- **Memory**: Persistent host memory + full user privileges → NEVER run bare-metal on machines holding prod keys or source code
- **⚠️ Gotcha**: Even after Trail of Bits audit & gateway hardening, enforce strict VM/container isolation & ban untrusted ClawHub skills

**⚙️ `~/.openclaw/openclaw.json & Container Isolation`**
```json
// ~/.openclaw/openclaw.json (run ONLY inside a secret-free Docker/VM; never bind publicly)
{ "update": { "checkOnStart": false }, "telemetry": { "enabled": false }, "gateway": { "bind": "127.0.0.1", "requireAuth": true } }
```

<a id="comm_ide"></a>
### 🔴 High Risk Commercial IDEs & Cloud Builders (6 Tools)
*JetBrains AI/Junie · Zed · Amp · v0 · Lovable · Replit* ｜ [Official Docs](https://www.jetbrains.com/help/ai-assistant/data-sharing.html)

- **Path**: JetBrains: Data Sharing → uncheck all `➔` v0 / Lovable / Replit: Training OFF + Private `➔` Zed telemetry OFF · Amp private
- **Training / Risk**: Zed/Amp/JB Paid zero-training ✅; ⚠️ JB Free & v0/Lovable/Replit personal train by default ❌
- **Memory**: JetBrains uses .junie/guidelines.md; never put secrets in Replit's replit.md
- **⚠️ Gotcha**: Drop empty .noai in JetBrains repos; Amp has no .ampignore; avoid Junie Brave Mode

<details open><summary>📷 Real Product Screenshot (jetbrains.com)</summary>

![JetBrains Official Settings → System Settings → Data Sharing](./assets/screenshots/jetbrains-data-sharing.png)

</details>

**⚙️ `~/.config/zed/settings.json & ~/.config/amp/settings.json`**
```json
// Zed: { "telemetry": { "diagnostics": false, "metrics": false } }
// Amp: { "amp.defaultVisibility": { "github.com/your-org/*": "private" } }
```

<a id="web_research"></a>
### 🔴 High Risk Research & General Web AI (4 Tools)
*Perplexity · NotebookLM · Manus · Poe* ｜ [Official Docs](https://www.perplexity.ai/hub)

- **Path**: Perplexity: AI Data Retention OFF + Clear Memory `➔` NotebookLM: Zero training (never click feedback) `➔` Manus: Opt-out + Private · Poe: Solid-shield only
- **Training / Risk**: NotebookLM zero-training ✅; Perplexity consumer ON ❌; Poe half-shield bots may train
- **Memory**: Perplexity/Poe keep old memory when toggled off; NotebookLM isolates per notebook
- **⚠️ Gotcha**: NotebookLM thumbs up/down triggers up to 3yr human review! Perplexity Sonar API is ZDR

## 🔧 One-Click Anti-Telemetry Environment Script (macOS / Linux)
```bash
export DO_NOT_TRACK=1
export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC="1" DISABLE_TELEMETRY="1" CLAUDE_CODE_DISABLE_AUTO_MEMORY="1"
export GEMINI_TELEMETRY_ENABLED="false" GEMINI_TELEMETRY_LOG_PROMPTS="false"
export GROK_TELEMETRY_ENABLED=0 GROK_TRACE_UPLOAD=0 GH_TELEMETRY=0
export OPENCODE_DISABLE_AUTOUPDATE=1 OPENCODE_DISABLE_SHARE=1 OPENCODE_DISABLE_MODELS_FETCH=1
export PI_TELEMETRY=0 PI_OFFLINE=1 T3CODE_TELEMETRY_ENABLED=false T3CODE_OTEL_SDK_DISABLED=true OTEL_SDK_DISABLED=true ORCA_TELEMETRY_DISABLED=1
export CODEBUDDY_CODE_ENABLE_TELEMETRY=0 CODEBUDDY_ARTIFACT_ENABLED=false
export QWEN_USAGE_STATISTICS_ENABLED=false QWEN_TELEMETRY_ENABLED=false
export MCODE_DISABLE_TELEMETRY=1 KIMI_DISABLE_TELEMETRY=1 KIMI_DISABLE_AUTO_MEMORY=1
export DSH_TELEMETRY_DISABLED=1 DSH_TELEMETRY_MODE=DISABLED
export AIDER_ANALYTICS_DISABLE=true GOOSE_TELEMETRY_OFF=1 GOOSE_TELEMETRY_ENABLED=false KILO_TELEMETRY_LEVEL=off OPENCLAW_NO_AUTO_UPDATE=1
```

## 🔍 Existing Guides & Prior Art Comparison

| Existing Resource | Coverage | Limitation | Real Screenshots? |
| :--- | :--- | :--- | :---: |
| [EFF — Opt Out of AI Tools Made by Big Tech](https://www.eff.org/pages/i-want-opt-out-ai-tools-or-training-made-big-tech) | US consumer Big Tech only (4–5 vendors) | No Coding Agents, IDEs, TOML/JSON, or CN ecosystem | No |
| [AIPolicyLog — AI Data Opt-Out Cheat Sheet](https://aipolicylog.com/guides/ai-data-opt-out-cheat-sheet/) | English Web Chats only (6–8 tools) | No IDEs/CLIs, no config files, no CN tools, no screenshots | No |
| [Redact.dev Blog (Single-Tool Opt-Out Guides)](https://redact.dev/blog/opt-out-github-ai-training) | Fragmented single-tool posts | Good UI captures, but no unified matrix, CLI configs, or CN tools | Partial |
| [DeleteMe — AI Privacy Settings Guides](https://joindeleteme.com/ai-privacy-settings/cursor-ai-privacy-settings-guide/) | Individual tool pages | Missing 2026 CLI Agents (Codex/Antigravity/Kiro/Qoder) & bilingual view | Partial |
| [Engadget / GhostVault / MEGA Blog](https://www.engadget.com/2268598/how-to-stop-ai-companies-training-your-data/) | Consumer media explainers (4–6 bots) | Text-heavy consumer overview; zero dev agents or config files | Few |
| [GitHub: hamarshehmhmd/optout (★0)](https://github.com/hamarshehmhmd/optout) | Early CLI scanner (4 tools only) | Only checks 4 tools; no Web/CN coverage or visual guide | No |
| [GitHub: pyamsoft/auto-ai-optout (★3)](https://github.com/pyamsoft/auto-ai-optout) | Browser extension (few sites) | Web-only; cannot configure IDEs, CLIs, or TOML/JSON | No |
| [Chinese Dev Blog Posts (cnblogs / binlin.wang)](https://blog.binlin.wang/posts/gpt-data-privacy.20260625) | Single-tool Chinese blog posts | Isolated notes; no cross-vendor matrix, configs, or English edition | Single |
| **This Project (AI Privacy Switches 2026)** | **26 Families · 68 Tools (US + CN + IDEs + CLIs + Web)** | **Trilingual SVG Map + 23 Real Screenshots + Interactive HTML/MD + Configs + EN/JA/ZH Excel & PPT** | **✅ 23 Verified** |

## 🤝 Contributing Real Screenshots (PRs Welcome)

We strictly use **zero fake UI mockups**. Redacted real screenshots for login-walled tools are welcome via PR — see [CONTRIBUTING.md](./CONTRIBUTING.md).

---

> **Joint participation.** ChatGPT, Grok Build, Devin, and Antigravity worked on this project together. The maintainer set the goals, reviewed the results, and decided what to keep. This is an independent project, not an official product of OpenAI, xAI, Cognition, or Google.

---

[← RootSeeker · All projects](https://github.com/xialuyu5-oss/xialuyu5-oss/blob/main/README.md)
