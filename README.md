# Skills

My Claude skills. Each folder is one skill, and every folder contains a `SKILL.md` file.

## My skills and third-party skills

| Skill | Source | Good for |
|---|---|---|
| `code-review-checklist` | mine | reviewing a diff before commit |
| `diagramming` | mine | architecture, overview, flow, swimlane and sequence diagrams in my style, built in Lucid |
| `verification-before-completion` | [obra/superpowers](https://github.com/obra/superpowers) (MIT) | no success claims without evidence |
| `frontend-design` | [anthropics/skills](https://github.com/anthropics/skills) | UI and visual design |
| `skill-creator` | [anthropics/skills](https://github.com/anthropics/skills) | writing and testing new skills |
| `webapp-testing` | [anthropics/skills](https://github.com/anthropics/skills) | Playwright testing of web apps |

## Matt Pocock's skills

From [mattpocock/skills](https://github.com/mattpocock/skills) (MIT). These are my defaults: they are installed globally (`~/.claude/skills`) and kept here as a reference copy. Skills marked *manual* only run when you type `/<name>`.

The workflow: `/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement` (one ticket) or `/implement-spec` (the whole spec, in parallel worktrees) → `code-review` → `pr`.

| Skill | Good for |
|---|---|
| `setup-matt-pocock-skills` | *manual*: run once per repo to set up the issue tracker, triage labels and domain docs |
| `grilling` | stress-testing a plan or decision |
| `grill-with-docs` | *manual*: grilling that also writes ADRs and the glossary as it goes |
| `domain-modeling` | the domain model: `GLOSSARY.md` and ADRs |
| `to-spec` | *manual*: turn the conversation into a spec on the issue tracker |
| `to-tickets` | *manual*: break a spec into tickets with blocking edges |
| `triage` | *manual*: move issues and external PRs through triage and write agent-ready briefs |
| `implement` | *manual*: implement one ticket or spec with TDD, then review |
| `implement-spec` | *manual*: implement a whole spec on an integration branch, one subagent per ticket |
| `tdd` | red-green-refactor, test-first |
| `diagnosing-bugs` | hard bugs, flaky tests and performance regressions |
| `code-review` | two-axis review: repo standards and the spec |
| `pr` | writing PR bodies (Summary, Evidence, Merge Danger) |
| `handoff` | *manual*: compact a conversation into a handoff doc for the next session |
| `teach` | *manual*: learn a new concept inside the workspace |

To install or update them globally (the copies here don't update on their own; re-copy after updating):
```bash
npx skills add mattpocock/skills@<name> -g -y
npx skills update
```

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
