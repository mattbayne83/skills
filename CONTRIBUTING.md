# Contributing

Thanks for adding to this collection. Skills here are **plain-markdown instruction files** that work in both GitHub Copilot and Claude Code — no build step, no dependencies. The bar is: one file a teammate can install in two minutes and trust to behave the same everywhere.

## Anatomy of a skill

Each skill lives in its own folder at the repo root. Use [`explain/`](explain/) as the reference:

```
<skill-name>/
├─ <skill-name>.prompt.md   # GitHub Copilot prompt file (canonical)
├─ SKILL.md                 # Claude Code version (same body, different frontmatter)
├─ INSTALL.md               # install guide (Copilot + Claude + paste-to-install)
└─ examples/                # optional sample output
```

If the skill should also work when this repo is open in VS Code, add a copy at `.github/prompts/<skill-name>.prompt.md` (keep it byte-identical to the one in the skill folder).

## Conventions

**Be tool-agnostic.** Don't hard-code one assistant's tools. Reference the question UI generically — Copilot's `vscode/askQuestions`, Claude's `AskUserQuestion` — and always give a fallback ("otherwise present a numbered list"). One file should run anywhere.

**Frontmatter.**
- Copilot `*.prompt.md`: `name`, `description`, `argument-hint`, `agent: agent`.
- Claude `SKILL.md`: `name`, `description` (the description is what triggers it, so make it specific — list trigger phrases and what *not* to use it for).

**Generated HTML** must be self-contained and offline: inline CSS/JS, **no web fonts, no CDNs** (corporate machines block them). If your skill emits an HTML artifact, reuse the locked "Broadsheet" house style from [`explain/explain.prompt.md`](explain/explain.prompt.md) so outputs stay consistent — paste its `<style>` block verbatim rather than inventing a new look.

**Keep it focused.** A skill does one thing well. If it needs a paragraph to describe, it's probably two skills.

## Adding a skill

1. Create the folder and files above.
2. Add a copy under `.github/prompts/` if it's workspace-usable.
3. Add a row to the table in [`README.md`](README.md).
4. **Test it both ways** before opening a PR:
   - Copilot: install the prompt file, run `/<skill-name>` in Agent mode.
   - Claude Code: drop `SKILL.md` in `~/.claude/skills/<skill-name>/`, start a new session, trigger it.
5. Open a PR (see the checklist in the template).

## Editing an existing skill

If a skill exists in more than one place (the skill folder **and** `.github/prompts/`), update **every** copy — they must stay identical. The CI-free way to check: `diff explain/explain.prompt.md .github/prompts/explain.prompt.md` should be empty.

## Reporting problems or ideas

Open an issue — there are templates for **bug reports** and **new-skill ideas**. The more concrete (trigger phrase, assistant + version, what you expected vs. got), the faster it gets sorted.
