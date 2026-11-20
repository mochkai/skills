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

## Using the skills
- **Agent farm** (`~/agents`): the library is loaded automatically. To preload skills into a specific agent, add this to its frontmatter:
  `skills: code-review-checklist, webapp-testing`
- **Any Claude Code session**: `claude --plugin-dir ~/skills`
- **Everywhere, permanently**: install it as a plugin from this repo once it is on GitHub.

## Licenses
Imported skills keep their upstream `LICENSE.txt`. Anthropic's document skills (docx, pdf, pptx, xlsx) are source-available rather than open source, so keep this repo **private** if you import them.
