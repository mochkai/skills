# Changelog

## [Unreleased]

### Changed
- `diagramming`: related diagrams go in one Lucid document, one tab per diagram (with how to copy a Standard Import page into the existing document), and YES/NO labels use `"side": "bottom"`.
- `diagramming`: labels, not sentences. Every box is a two-to-five-word label naming the component and what it does ("SNS message trigger"), never narration, in flowcharts for non-technical readers too.

### Added
- `diagramming`: my house style for architecture, flow and sequence diagrams in Lucid (shapes, colours and what they mean, AWS 2024 icon classes, layout grid, labels), when to use each type (flowcharts first for non-technical readers), how to build and check them with the Lucid MCP tools, and how to put one on the portfolio. Three example exports in `diagramming/examples/`.
- Reference copies of the 15 installed Matt Pocock skills (`code-review`, `diagnosing-bugs`, `domain-modeling`, `grill-with-docs`, `grilling`, `handoff`, `implement`, `implement-spec`, `pr`, `setup-matt-pocock-skills`, `tdd`, `teach`, `to-spec`, `to-tickets`, `triage`), each with its MIT `LICENSE.txt`.

### Removed
- `systematic-debugging` and `test-driven-development`, which overlap Matt Pocock's `diagnosing-bugs` and `tdd` (now the defaults). The old `code-review` and `diagnosing-bugs` copies were replaced by the current upstream versions.

### Changed
- README: split into my/third-party skills and Matt Pocock's skills, with his workflow and install/update commands.
