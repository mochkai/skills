# Skills

My Claude skills. Each folder is one skill, and every folder contains a `SKILL.md` file.

| Skill | Source |
|---|---|
| `code-review-checklist` | mine |
| `webapp-testing` | [anthropics/skills](https://github.com/anthropics/skills) |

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
