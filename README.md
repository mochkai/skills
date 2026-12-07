# Skills

My Claude skills. Each folder is one skill, and every folder contains a `SKILL.md` file.

| Skill | Source | Good for |
|---|---|---|
| `code-review-checklist` | mine | reviewing a diff before commit |
| `verification-before-completion` | [obra/superpowers](https://github.com/obra/superpowers) (MIT) | no success claims without evidence |
| `frontend-design` | [anthropics/skills](https://github.com/anthropics/skills) | UI and visual design |
| `skill-creator` | [anthropics/skills](https://github.com/anthropics/skills) | writing and testing new skills |
| `webapp-testing` | [anthropics/skills](https://github.com/anthropics/skills) | Playwright testing of web apps |

Matt Pocock's skills (`tdd`, `code-review`, `diagnosing-bugs`, `implement`, `implement-spec` and others) are installed globally with `npx skills add mattpocock/skills@<name> -g -y`, so they are not copied here. They are the defaults; this library only holds skills that don't overlap with them.

Third-party skills were found on [skills.sh](https://www.skills.sh/) and reviewed before being added (2026-11-20).

## Use a skill in a project
Copy the skill's folder into the project's `.claude/skills/` folder and commit it with the project:
```bash
mkdir -p ~/code/my-app/.claude/skills
cp -r ~/skills/code-review-checklist ~/code/my-app/.claude/skills/
```

## Add a skill
Create `<skill-name>/SKILL.md`:
```markdown
---
name: skill-name
description: What it does and when to use it.
---

Instructions...
```

To grab an official skill, copy its folder from https://github.com/anthropics/skills (under `skills/`). Keep its `LICENSE.txt` with it.
