# Changelog

## [Unreleased]

### Changed
- `diagramming`: box and line details. Boxes are 160 × 80 and grow to 160 × 120 or 240 × 80 (never both), with 4 px outlines and 6 px corners; arrow lines get 6 px rounded elbows; all text is 8 pt, titles included; an icon sits in a 50 px circle on top of its step, with 80 px circles kept for flow starts and system overviews.
- `diagramming`: large systems. Adds colour-coded layer boxes for architecture diagrams, one-page layer overviews, and swimlanes with an AWS icon at the top of each lane and red error responses. Also: older diagrams get the standard line width, arrowheads and colours when they are revised, in a copied tab. Lines are steel grey (`#6F7681`) in every diagram type, dashed into observability in overviews.
- `diagramming`: new flowchart style from the approved "Lambda flow" diagram: 160 × 80 boxes, 80 px gaps, aligned branches, 3 px lines with "Equilateral Arrow" heads, labels beside lines (next to the receiving block on multi-way decisions), icons for outside resources, and one shared error path. Adds system flow versus code flow, how to edit a tab without undoing hand edits, and `examples/code-flow.png`.
- `diagramming`: related diagrams go in one Lucid document, one tab per diagram (with how to copy a Standard Import page into the existing document), and YES/NO labels use `"side": "bottom"`.
- `diagramming`: labels, not sentences. Every box is a two-to-five-word label naming the component and what it does ("SNS message trigger"), never narration, in flowcharts for non-technical readers too.

### Added
- `diagramming`: my house style for architecture, flow and sequence diagrams in Lucid (shapes, colours and what they mean, AWS 2024 icon classes, layout grid, labels), when to use each type (flowcharts first for non-technical readers), how to build and check them with the Lucid MCP tools, and how to put one on the portfolio. Three example exports in `diagramming/examples/`.
- Reference copies of the 15 installed Matt Pocock skills (`code-review`, `diagnosing-bugs`, `domain-modeling`, `grill-with-docs`, `grilling`, `handoff`, `implement`, `implement-spec`, `pr`, `setup-matt-pocock-skills`, `tdd`, `teach`, `to-spec`, `to-tickets`, `triage`), each with its MIT `LICENSE.txt`.

### Removed
- `systematic-debugging` and `test-driven-development`, which overlap Matt Pocock's `diagnosing-bugs` and `tdd` (now the defaults). The old `code-review` and `diagnosing-bugs` copies were replaced by the current upstream versions.

### Changed
- README: split into my/third-party skills and Matt Pocock's skills, with his workflow and install/update commands.
