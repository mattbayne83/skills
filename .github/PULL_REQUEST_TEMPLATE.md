<!-- Thanks for contributing! Keep PRs focused on one skill or one fix. -->

## What this changes

<!-- New skill? Bug fix? Doc update? One or two lines. -->

## Checklist

- [ ] Scoped to one skill / one change
- [ ] Stayed **tool-agnostic** (references `vscode/askQuestions` / `AskUserQuestion` with a numbered-list fallback)
- [ ] Tested in **GitHub Copilot** (`/<skill>` in Agent mode) and/or **Claude Code** (new session)
- [ ] If the skill exists in more than one place, **all copies are identical** (`diff <skill>/<skill>.prompt.md .github/prompts/<skill>.prompt.md` is empty)
- [ ] Any generated HTML is self-contained and offline (no web fonts / CDNs)
- [ ] Updated the skills table in `README.md` (for a new skill)
