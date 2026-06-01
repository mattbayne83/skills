# skills

A small collection of portable AI assistant **skills** — reusable instruction files that add a capability to your coding assistant. They're plain markdown, so the same skill works in **GitHub Copilot** (VS Code) and **Claude Code**, with no dependencies and no build step.

## What's inside

| Skill | What it does | Install |
|-------|--------------|---------|
| [**explain**](explain/) | Teaches you any concept the Socratic way, then builds an interactive offline HTML explainer | [guide](explain/INSTALL.md) |

## ✦ explain

![A learning-journey card produced by the explain skill — "How Git Actually Works"](explain/examples/git-journey-card.png)

Ask it to explain something and it runs a real tutor's loop instead of dumping a wall of text:

1. **Gauges your level** — a couple of quick multiple-choice questions about what you already know and what you're after.
2. **Tailors a summary** — a short written explainer pitched at *your* level (beginner analogy vs. expert precision).
3. **Offers a visual** — and if you say yes, builds a **self-contained, offline HTML page** that opens in your browser.
4. **Captures the journey** — asks what clicked for you, then adds a shareable **learning-journey card** to the page: the question you asked → the visual that made it land → your takeaway. One **Download PNG** button saves it as a 1200×630 image for your notes or to share.

The generated pages use a locked **"Broadsheet"** editorial design (serif body, warm paper, a single accent, margin sidenotes, and at most one interactive figure) — so they read like a magazine article, never like generic AI output. System fonts only; everything works by double-clicking, even on locked-down machines. The PNG export is pure browser (SVG → canvas), so it stays offline and dependency-free too.

**See a real output:** [`explain/examples/git.html`](explain/examples/git.html) — *"How Git Actually Works,"* with a drive-it-yourself staging-area simulator and a learning-journey card at the foot of the page. Download it and open in any browser (GitHub won't render HTML inline).

![The explain skill's output for "How Git Actually Works" — an editorial article with an interactive staging-area simulator and margin sidenotes](explain/examples/git-preview.png)

### Quick install

**GitHub Copilot (VS Code):**
1. `Cmd/Ctrl+Shift+P` → **"Chat: New Prompt File"** → choose **User** → name it `explain`
2. Paste the contents of [`explain/explain.prompt.md`](explain/explain.prompt.md) → save
3. In Copilot Chat, switch to **Agent** mode and type `/explain how git works`

> If you clone this repo and open it in VS Code, `/explain` already works in the workspace — it's wired up at [`.github/prompts/explain.prompt.md`](.github/prompts/explain.prompt.md).

**Claude Code:**
Copy [`explain/SKILL.md`](explain/SKILL.md) to `~/.claude/skills/explain/SKILL.md` and start a new session. Then just say *"explain X"*.

Full step-by-step (and a paste-to-install option that works on any OS) is in **[explain/INSTALL.md](explain/INSTALL.md)**.

## Repository layout

```
skills/
├─ README.md
├─ LICENSE
├─ .github/prompts/
│  └─ explain.prompt.md      # makes /explain work when this repo is open in VS Code
└─ explain/
   ├─ SKILL.md               # Claude Code version
   ├─ explain.prompt.md      # GitHub Copilot version (canonical)
   ├─ INSTALL.md             # install guide (Copilot + Claude + paste-to-install)
   └─ examples/
      ├─ git.html               # sample generated output
      ├─ git-preview.png        # README screenshot — the article
      └─ git-journey-card.png   # README screenshot — the learning-journey card
```

## Adding another skill

Each skill is a folder under the repo root containing a Copilot `*.prompt.md` and/or a Claude `SKILL.md`, plus an `INSTALL.md`. Keep skills **tool-agnostic**: reference the assistant's own question UI (Copilot's `vscode/askQuestions`, Claude's `AskUserQuestion`) and fall back to a plain numbered list, so one file runs anywhere. Add a row to the table above and a `.github/prompts/` copy if it should work in this workspace.

## License

[MIT](LICENSE) — use it, fork it, adapt it.
