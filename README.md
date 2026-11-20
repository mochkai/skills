# Skills library

My Claude skills, both my own and ones imported from official repositories, kept in one git repo. The repo is also a **Claude Code plugin** (`my-skills`), so every skill is available as `my-skills:<name>`.

```
skills/<name>/SKILL.md        one folder per skill (plus any scripts or reference files)
skills/<name>/UPSTREAM.json   only on imported skills: source repo + commit it came from
sources.tsv                   upstream repos you can import from
.upstream/                    local clones of those repos (git-ignored cache)
```

## Commands (`bin/skills`)
```bash
bin/skills fetch                          # clone/update all upstreams in sources.tsv
bin/skills list [anthropics]              # browse upstream skills (✓ = already imported)
bin/skills import anthropics pdf          # copy one into skills/pdf, recording its origin commit
bin/skills import anthropics pdf my-pdf   # ...or import under a different name
bin/skills new my-skill "What it does. Use when ..."   # scaffold your own
bin/skills diff pdf                       # your edits since import + upstream changes since
bin/skills update pdf                     # 3-way merge upstream changes into your edited copy
bin/skills validate                       # check every SKILL.md
bin/skills mine                           # list your library
```
Add more upstreams by appending `name<TAB>git-url` to `sources.tsv`, then run `bin/skills fetch`.

## Attaching skills to a project
Skills are attached **per project**. They are copied into `<project>/.claude/skills/`, where Claude Code loads them for that project only (CLI, VS Code, desktop app and agent farm alike). Each copy's library version is recorded in `<project>/.claude/skills.lock.json`.
```bash
bin/skills attach ~/code/my-app code-review-checklist webapp-testing
git -C ~/code/my-app add .claude && git -C ~/code/my-app commit -m "Attach skills"

bin/skills attached ~/code/my-app      # up to date / library newer / edited in project
bin/skills sync ~/code/my-app          # pull newer library versions (never overwrites in-project edits)
bin/skills detach ~/code/my-app webapp-testing
```
- **Agent farm**: agents see only the skills **committed** in the target repo. To preload a skill into a specific role, add `skills: code-review-checklist` to that agent's frontmatter in `~/agents/agents/*.md`.
- **Workflow**: edit skills here in the library, commit, then `sync` each project. If you edit a skill inside a project, `sync` skips it until you move the change back here.
- The repo is also a plugin (`.claude-plugin/`). Use `claude --plugin-dir ~/skills` to try the whole library in a one-off session without attaching anything.

## Licenses
Imported skills keep their upstream `LICENSE.txt`. Anthropic's document skills (docx, pdf, pptx, xlsx) are source-available rather than open source, so keep this repo **private** if you import them.
