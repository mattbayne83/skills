# skills

A small collection of portable AI assistant **skills** — reusable instruction files that add a capability to your coding assistant. They're plain markdown, so the same skill works in **GitHub Copilot** (VS Code) and **Claude Code**, with no dependencies and no build step.

## What's inside

| Skill | What it does | Install |
|-------|--------------|---------|
| [**explain**](explain/) | Teaches you any concept the Socratic way, then builds an interactive offline HTML explainer | [guide](explain/INSTALL.md) |
| [**shape**](shape/) | Pressure-tests a product opportunity, renders a GO / SHARPEN / NEEDS-EVIDENCE / KILL verdict, then builds an ONEOK-styled Opportunity Brief | [guide](shape/INSTALL.md) |

## ✦ explain

![A real explainer the skill generated — "How Git Actually Works," an offline editorial page with an interactive staging-area simulator and margin sidenotes](explain/examples/git-preview.png)

Ask it to explain something and it runs a real tutor's loop instead of dumping a wall of text:

1. **Gauges your level** — a couple of quick multiple-choice questions about what you already know and what you're after.
2. **Tailors a summary** — a short written explainer pitched at *your* level (beginner analogy vs. expert precision).
3. **Offers a visual** — and if you say yes, builds a **self-contained, offline HTML page** that opens in your browser.
4. **Captures the journey** — asks what clicked for you, then adds a shareable **learning-journey card** to the bottom of the page: your question and your takeaway, set as a clean editorial quote. One **Download PNG** button saves it as a 1200×630 image (works in every browser) for your notes or to share.

The generated pages use a locked **"Broadsheet"** editorial design (serif body, warm paper, a single accent, margin sidenotes, and at most one interactive figure) — so they read like a magazine article, never like generic AI output. System fonts only; everything works by double-clicking, even on locked-down machines. The PNG export is pure browser (SVG → canvas), so it stays offline and dependency-free too.

**Try the real thing:** [`explain/examples/git.html`](explain/examples/git.html) — download it and open in any browser to drive the staging-area simulator yourself (GitHub won't render HTML inline).

### Quick install

**GitHub Copilot (VS Code):**
1. `Cmd/Ctrl+Shift+P` → **"Chat: New Prompt File"** → choose **User** → name it `explain`
2. Paste the contents of [`explain/explain.prompt.md`](explain/explain.prompt.md) → save
3. In Copilot Chat, switch to **Agent** mode and type `/explain how git works`

> If you clone this repo and open it in VS Code, `/explain` already works in the workspace — it's wired up at [`.github/prompts/explain.prompt.md`](.github/prompts/explain.prompt.md).

**Claude Code:**
Copy [`explain/SKILL.md`](explain/SKILL.md) to `~/.claude/skills/explain/SKILL.md` and start a new session. Then just say *"explain X"*.

Full step-by-step (and a paste-to-install option that works on any OS) is in **[explain/INSTALL.md](explain/INSTALL.md)**.

## ✦ shape

![A real Opportunity Brief the skill generated — a KILL verdict on a "real-time executive operations dashboard," with the orange verdict chip, an evidence ledger splitting what we know from what we're assuming, and a near-empty confidence meter](shape/examples/kill-preview.png)

Built for the moment a team is about to build something *because it makes sense* — before anyone has checked whether the problem is real. Describe an opportunity and it runs a **challenge-first gauntlet** instead of nodding along:

1. **Challenges it** — a Socratic interview, one question at a time: what's the actual pain, who *specifically* has it, is this evidence or assumption, what happens if we do nothing, what's the cheapest way to learn? It pushes back when an answer is an assumption dressed as a fact, and flags contradictions in real time.
2. **Renders a gated verdict** — **GO**, **SHARPEN**, **NEEDS-EVIDENCE**, or **KILL**. The gate has teeth: only GO proceeds to a build. It can also *narrow* the bet ("GO — but on a smaller opportunity than you walked in with"), which is often the most valuable outcome.
3. **Shapes the survivors** — turns the validated bet into an **Opportunity Brief**: a self-contained HTML one-pager with an **evidence ledger** (what we know vs. what we're assuming, with a confidence meter) and **3–6 ordered build slices** devs can parse into work.

The brief uses a locked **ONEOK / Swift** design system — Process Blue, Navy, Open Sans, the angular diamond motif — so it reads like a real briefing document, not generic AI output. A KILL or NEEDS-EVIDENCE still produces a brief: the honest "why-not," plus what would change the verdict.

**See real output:** [`shape/examples/`](shape/examples/) has a brief at each verdict — [GO](shape/examples/terminal-outage-alerts.html), [NEEDS-EVIDENCE](shape/examples/predictive-load-eta.html), [KILL](shape/examples/exec-ops-dashboard.html) (download and open in any browser; GitHub won't render HTML inline).

### Quick install

**GitHub Copilot (VS Code):** `Cmd/Ctrl+Shift+P` → **"Chat: New Prompt File"** → **User** → name it `shape` → paste [`shape/shape.prompt.md`](shape/shape.prompt.md) → in Agent mode, `/shape <your opportunity>`.

**Claude Code:** copy [`shape/SKILL.md`](shape/SKILL.md) to `~/.claude/skills/shape/SKILL.md`, start a new session, then say *"shape this opportunity: …"* or *"is X worth building?"*

Full guide in **[shape/INSTALL.md](shape/INSTALL.md)**.

## Repository layout

```
skills/
├─ README.md
├─ LICENSE
├─ .github/prompts/
│  ├─ explain.prompt.md      # makes /explain work when this repo is open in VS Code
│  └─ shape.prompt.md        # makes /shape work when this repo is open in VS Code
├─ explain/
│  ├─ SKILL.md               # Claude Code version
│  ├─ explain.prompt.md      # GitHub Copilot version (canonical)
│  ├─ INSTALL.md             # install guide (Copilot + Claude + paste-to-install)
│  └─ examples/
│     ├─ git.html               # sample generated output
│     └─ git-preview.png        # README screenshot of the rendered page
└─ shape/
   ├─ SKILL.md               # Claude Code version
   ├─ shape.prompt.md        # GitHub Copilot version (canonical)
   ├─ INSTALL.md             # install guide (Copilot + Claude + paste-to-install)
   └─ examples/
      ├─ terminal-outage-alerts.html   # sample GO brief
      ├─ predictive-load-eta.html      # sample NEEDS-EVIDENCE brief
      └─ exec-ops-dashboard.html       # sample KILL brief
```

## Adding another skill

Each skill is a folder under the repo root containing a Copilot `*.prompt.md` and/or a Claude `SKILL.md`, plus an `INSTALL.md`. Keep skills **tool-agnostic**: reference the assistant's own question UI (Copilot's `vscode/askQuestions`, Claude's `AskUserQuestion`) and fall back to a plain numbered list, so one file runs anywhere. Add a row to the table above and a `.github/prompts/` copy if it should work in this workspace.

## License

[MIT](LICENSE) — use it, fork it, adapt it.
