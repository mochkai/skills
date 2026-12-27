---
name: diagramming
description: Thiago's house style for architecture, flow and sequence diagrams, built in Lucid. Use whenever you draw, redraw or review a diagram for him (portfolio pages, client handovers, case studies, proposals), so every new diagram matches the ones he has already approved.
---

# Diagramming

Every diagram should look like it came from the same hand. The reference diagrams are:

- `examples/architecture.png`: the serverless integration platform architecture (Lucid: "Portfolio - Serverless integration platform", page "Architecture").
- `examples/sequence.png`: the same platform as a sequence diagram (same document, page 2). Thiago likes this one as it is.
- `examples/code-flow.png`: what happens inside that platform's Lambda (same document, "Lambda flow" tab). **The model for every flowchart**: sizes, spacing, lines, label placement, icons and error path.
- `examples/flowchart.png`: the platform's lifecycle as a flowchart. An older drawing: follow its wording only (short, direct, naming each component), not its box sizes or line width.
- The client workflow diagrams in Lucid ("... - Workflow Diagrams"): the reference for outline colours, badges and system overviews. They are client work, so never copy their content, names or logos into anything public. Take only the style described below.

Look at the example PNGs before drawing. When in doubt, open the Lucid documents and copy what they do.

## Pick the diagram type for the audience

| Type | Use it for | Audience |
|---|---|---|
| **Flowchart** (default) | what happens, in what order, and which decisions change the path | anyone, especially non-technical readers: clients, managers, recruiters |
| **Architecture** | which resources exist and how data moves between them | technical readers |
| **Layer overview** | the parts of a large system on one page: one box per layer, no individual resources | anyone; the way into a detailed architecture diagram |
| **Swimlane** | one request step by step, with a column per service, including every error response | technical readers |
| **Sequence** | the exact order of calls between systems, including optional branches and replies | technical readers who need the detail |

A flowchart takes one of two **perspectives**. Settle which one before drawing, and ask if the request doesn't say:

- **System flow:** the journey across resources (gateway, queue, function, third party).
- **Code flow:** what one service does inside, step by step (receive, fetch, validate, map, decide, send). Other resources appear only as icons beside the step that calls them.

Prefer flowcharts: they are the easiest to explain to non-technical people. When a technical diagram is needed, pair it with a flowchart of the same thing whenever the reader might not be technical (for example an architecture for engineers and a flowchart of the same lifecycle for everyone else).

## Shared rules (all types)

- **Tool:** Lucid, through the Lucid MCP tools (see "Building it in Lucid" below). Thiago edits the diagrams there afterwards, so they must be real Lucid shapes, not images.
- **Font:** Inter, **8 pt** for all text, titles included (bold). Text is black (`#000000`) or near-black (`#282C33`).
- **Background:** plain white. No shadows, gradients, fills behind groups or decorative shapes.
- **Lines:** Lucid's "steel" grey (`#6F7681`), 3 px, in every diagram type (the darker "smoke" grey, `#4C535D`, is the old style), solid, elbow (right-angle) routing with **6 px rounded corners**, filled triangle arrowheads ("Equilateral Arrow"). One arrowhead in the direction of flow; arrowheads on both ends only when data really goes both ways (read and write, request and response, auth).
- **Flow direction:** top to bottom. Side branches go right (or left when the right is taken) and rejoin the main column below.
- **Grid:** snap everything to a 40 px grid and line shapes up in columns, so most lines are straight. A line never crosses a shape.
- **Words: labels, not sentences.** A diagram is a direct map of what happens in the system, not a story told with arrows. Each box is a short label of two to five words that names the component and what it does: "API Gateway", "API key valid?", "Payload stored in S3", "SNS message trigger", "SQS queue", "Lambda reads payload from S3", "Third-party API call". Never narrate ("Announce that a new alert has arrived", "Wait in line to be processed"). Name the real component even in a flowchart for non-technical readers: it is the box's shape, colour and order that make it easy to follow, not friendlier wording. Use `+` and `/` to keep labels short ("Payload + JSON config header", "Ticket created / updated"). Sentence case. Spell-check every label (past diagrams shipped with "Agateway", "manualy", "sumary", "Exmple").
- **Title:** one bold title per page when the diagram stands alone (a client handover): 8 pt bold, `#282C33`, centred above the diagram, phrased as what the reader learns ("Rollout: who, in what order, and how we know"). Portfolio images have no title inside: the page caption names them.

## Flowcharts

The reference: `examples/code-flow.png`. Each shape's **outline colour says who or what owns the step**; fills stay white.

### Shapes

| Shape | Lucid class | Size | Use |
|---|---|---|---|
| Process (rectangle) | `ProcessBlock` | 160 × 80, or 160 × 120 / 240 × 80 | a step |
| Decision (diamond) | `DecisionBlock` | 160 × 160 | a yes/no question, ending in "?" ("Pod found?", "Targets met?") |
| Terminator (pill) | `TerminatorBlockV2` | 160 × 80, or 160 × 120 / 240 × 80 | where a path starts or ends: a trigger, the last step ("Send request"), an error that stops the run ("Log error and stop", in red) |
| AWS icon | AWS 2024 class (table below) | 80 × 80 | a resource a step calls, beside that step, name below the icon |
| Third-party icon | `GenericWebSAP2025`, blue `#2395FF` | 80 × 76 | the third-party system: beside each step that calls it, and at the end of the flow when it receives the result. Repeat the icon rather than drawing long lines to a single one |
| Circle connector | `ConnectorBlock` | 160 × 160 | a jump to another flow ("GoTo: Create pod"), in grey |
| Brand icon in a circle | the brand's block (for example `SFASalesforceLogoBlock`) inside an 80 × 80 circle outlined in the brand's colour | 80 | an external system that starts the flow (at the top) |
| Small brand badge | a 50 × 50 circle with the brand icon inside, centred on the top edge of the step: outlined in the step's colour (`SlackAgenticBlock`), or a filled brand circle (phone, sparkles) | 50 | the default for a step that has an icon: it happens in that tool or calls that service (a Slack message, a call summary fetch, an AI check) |
| Brand icon in a filled circle | the brand colour as fill, white glyph (phone for a call recorder, sparkles for AI) | 80 | a service in a system overview, beside our service with a two-way arrow and its name below |

Block outlines are **4 px** with **6 px rounded corners**. Text inside is Inter 8 pt, centred, **two lines at most and ideally a few words**.

**Box size:** start at 160 wide × 80 high. When the label doesn't fit, grow in one direction only, whichever suits the content: 160 × 120 (a third line, a badge over a two-line label, or neighbours close by) or 240 × 80 (long words, free space at the sides). Never 240 × 120.

### Outline colours

| Colour | Hex | Meaning |
|---|---|---|
| Orange | `#FC9432` | the default: a step our own service or workflow performs, and its decisions |
| Blue | `#0084CB` | an external system of record (CRM, source platform) and things that happen there: the trigger, a record update, a signal written back, the people outside (buyers) |
| Purple | `#BA23F6` | a human-in-the-loop touchpoint: a message or approval request to a person (Slack, email) |
| Red | `#E81313` | a risk, failure or alert path; something that must never happen; a step where things can be lost (a queue) |
| Green | `#42AD03` | in scope, safe, done: scope and success notes |
| Grey | `#6F7681` | neutral ends ("Drop event"), jumps to other flows, and every line |

### Lines and labels

- **3 px**, `#6F7681`, elbow with 6 px rounded corners, "Equilateral Arrow" heads. Set the head explicitly: the plain "Arrow" style is too narrow. A failure path is the one line drawn in red (`#E81313`).
- A step that calls a resource and gets something back has a two-way arrow to its icon.
- **Labels never sit on top of a line**; they go beside it.
- Decision branches are labelled **YES** and **NO**: uppercase, bold, black, 8 pt, next to where the line leaves the diamond: right of a line going down, above a line going sideways. The main path (usually YES) continues down; the other branch goes sideways. In Standard Import, use `"side": "bottom"`: it puts the labels right of a downward line and above a sideways one, as in the references. (`"top"` puts them on the opposite sides.) When a side branch rejoins the main line from the right just below the diamond, put that YES on the left so it stays clear of the join.
- A decision with **more than two branches** is one diamond ("Create, update or delete?"), not a chain of them. Each branch label (CREATE, UPDATE, DELETE, same style) goes next to the arrowhead of the block it leads to, not next to the diamond.
- Other line labels (in system overviews) are lower case, 8 pt, and say what travels: "trigger event", "call summary", "risk flags", "create, update", "auth".

### Layout

- One main column, with an **80 px gap** between neighbouring shapes in both directions: a 160 px pitch after a box, 240 px after a decision, and columns 240 px apart centre to centre.
- A decision sits on the column's centre line; its side branch lands in the next column.
- **Align the branches:** blocks reached by going sideways and down share a row with the block that goes straight down, and side blocks share columns all the way down the page.
- **Error path:** failed checks lead to one shared red "Log error and stop" pill in the side column, with a red arrow to the logging icon (CloudWatch).
- **Order steps by what they depend on.** Anything that calls a third party needs its token first, so: get the token, "Token valid?" (NO: renew it at the third party, then rejoin), check the cache, "Cache enough?" (NO: look the record up at the third party, then rejoin), decide, build the request, send. Show each of those third-party calls.
- Loops (retry, "edit and try again") go back up on the outside of the column and enter the target from the side.
- Several short scenarios (use cases, risks) sit side by side as separate columns under one title, each starting from a pill or brand circle, rather than one giant chart.
- A **system overview** ("Handover: systems and data flows") is a flowchart too: our service in the middle (orange), external systems around it as brand circles or blue boxes, people as purple boxes with a badge, and labelled two-way arrows for each data exchange.

## Architecture diagrams

The reference: `examples/architecture.png`.

- **Real AWS icons** from Lucid's AWS 2024 library (`namedShape`, class names below), every one 80 × 80 with no outline. One icon per real resource. Never draw a service with basic shapes.
- **Label to the side, not below:** the text sits left of the icon, right-aligned, Inter 8 pt, in the words a reader uses ("S3", "SNS", "Lambda function"), two lines at most. A label goes below the icon only when the left side is taken (the DynamoDB table beside the Lambda in the reference).
- **External platforms** use the generic web icon (`GenericWebSAP2025`, 80 × 76): grey `#5B738B` for the source that sends data in, blue `#2395FF` for the third party it lands in. Label it by role: "Source platform", "Third-party platform".
- **Spine:** the request path is one vertical column, top (source) to bottom (destination), icons 80 px apart (a 160 px pitch).
- **Side resources** (a database, a cache) sit to the right of the resource that uses them, on the same row.
- **Lines:** 3 px, `#6F7681`, elbow with 6 px rounding, filled arrowheads. Two-way arrows for read/write. A loop back up the spine (a token cache read from and written to S3) runs on the right of the column.
- **Line labels** say what travels, Inter 8 pt, black, beside the line: "Webhook + configuration headers", "OAuth token cache".
- **Cross-cutting concerns** (monitoring, logging): a dashed curly brace (`BraceNoteBlock`, 3 px `#6F7681`, dashed) spanning the resources it covers, with a dashed arrow from its tip to the service on the right (CloudWatch). Don't draw a line from every resource.
- **No layer boxes** for a small system: the spine and the brace say enough. Use the layer boxes below when a single spine no longer fits.

### Large systems: layer boxes

When a system has several groups of resources (frontend, API, data and so on), draw one box per layer around its icons.

- **Box:** Lucid's container (`SparkContainerBlock`), square to the grid, transparent fill, 2 px outline in the layer's colour, with a header row. The title sits at the left of the header, bold, in capitals and in the same colour ("API LAYER").
- **One colour per layer**, the same in every diagram of that system, overview included:

| Layer | Hex |
|---|---|
| Frontend | `#1071E5` |
| API | `#008573` |
| AI | `#635DFF` |
| Data | `#D916A8` |
| Processing | `#008A0E` |
| Observability | `#E81313` |

- Resources inside follow the architecture rules above (80 × 80 icons, short labels, 3 px `#6F7681` lines). People and incoming events sit outside the boxes.
- Lines between layers leave and enter through clear space: never through an icon or its label, and never along a box's edge.
- Observability applies to the whole system, so its box stands alone, with no line from each layer.

### AWS 2024 class names

| Resource | `className` | Icon colour |
|---|---|---|
| API Gateway | `ArchAmazonAPIGatewayAWS2024` | `#8C4FFF` |
| Lambda | `ArchAWSLambdaAWS2024` | `#ED7100` |
| S3 | `ArchAmazonSimpleStorageServiceAWS2024` | `#7AA116` |
| SNS | `ArchAmazonSimpleNotificationServiceAWS2024` | `#E7157B` |
| SQS | `ArchAmazonSimpleQueueServiceAWS2024` | `#E7157B` |
| DynamoDB | `ArchAmazonDynamoDBAWS2024` | `#C925D1` |
| CloudWatch | `ArchAmazonCloudWatchAWS2024` | `#E7157B` |
| EventBridge | `ArchAmazonEventBridgeAWS2024` | `#E7157B` |
| Bedrock | `ArchAmazonBedrockAWS2024` | `#01A88D` |
| CloudFront | `ArchAmazonCloudFrontAWS2024` | `#8C4FFF` |
| Route 53 | `ArchAmazonRoute53AWS2024` | `#8C4FFF` |
| WAF | `ArchAWSWAFAWS2024` | `#DD344C` |
| IAM | `ArchAWSIdentityandAccessManagementAWS2024` | `#DD344C` |
| RDS | `ArchAmazonRDSAWS2024` | `#C925D1` |
| Fargate | `ArchAWSFargateAWS2024` | `#ED7100` |
| EC2 | `ArchAmazonEC2AWS2024` | `#ED7100` |

Anything else: look it up in `lucid://shape-libraries/aws-2024/common` or the per-category catalogues (`lucid://shape-libraries/aws-2024/{category}`). Azure and Google Cloud have their own libraries there.

## Layer overviews

The one-page summary of a large system. Draw it before the detailed architecture, and use the same layers and colours.

- One white rectangle per layer (`SparkRectangleBlock`, 400 × 80, or 120 high when the second line wraps), 3 px outline in the layer's colour.
- Two lines of text: the layer's name, then its technologies in smaller, lighter text ("API Layer" / "API Gateway + Lambda").
- What starts a path (the user, a webhook) is a pill, 240 × 80, outlined in orange `#ED7100`.
- 80 px gaps. Two-way arrows where layers exchange data, one-way **dashed** arrows into observability, which set monitoring apart from the request path. Lines from stacked layers share one route down the side.
- No AWS icons: those belong in the detailed diagram.

## Swimlanes

For one API request or process that crosses several services.

- **One column per service** (`AdvancedSwimLaneBlock`), 320 px wide, in the order the request reaches them: the client first, data stores last. All the lanes of a diagram have the same height.
- **Lane header:** the service's real AWS icon, 80 × 80, on the left, with its name beside it ("SQS / Payload queue").
- **Title** above the lanes, bold, naming the request or process ("POST Integration", "Webhook processing").
- **Steps** sit in the lane of the service that does them: 240 × 80 rectangles and 160 × 120 decisions, white. Outlines and lines are 3 px `#6F7681`: the lane already says who owns the step, so the outline doesn't need to.
- **Starts and ends** (the request, every response) are pills in the client's lane.
- **Error responses** are red pills (`#E81313` outline and text) in the client's lane, on the same row as the check that failed, with the status code first ("401 Error response / Unauthorized request"). The success response comes last, in grey.
- Every decision has both branches, and every branch ends in a response or an end.
- Yes/No labels follow the flowchart rules: beside the line, never on it.
- One diagram per request. When a check leads to another request's flow, end in a pill that names it ("Go to POST Integration flow").

## Sequence diagrams

The reference: `examples/sequence.png`. Keep this style exactly.

- Build it with `lucid_create_sequence_diagram` (PlantUML) and Lucid's default blue theme. Don't restyle it.
- **Participants** in the order the request travels, left to right: the source, each resource, then the third party at the far right. Data stores (S3, DynamoDB) are `database` participants (cylinders); everything else is a box. Name them plainly: "Monitoring platform", "API Gateway", "Lambda", "Third-party tool".
- **Messages** are short labels of what happens: "Store the payload", "Read the stored OAuth token", "Send the reshaped payload".
- **Replies** that matter are dashed return arrows ("Access token", "Response"). Leave out replies that add nothing.
- **Internal work** inside one participant is a note over it ("Reshape the payload as the configuration says").
- **Conditional steps** go in an `opt` group with the condition in brackets ("[No usable token]"); alternatives in `alt`.

## Building it in Lucid

1. Read the Lucid MCP guides first: `lucid://skills/diagram-specification` (Standard Import JSON), plus `lucid://skills/diagram-layout` and `lucid://skills/diagram-layout-flowchart` for flowcharts, or `lucid://skills/sequence-diagram-specification` for sequence diagrams.
2. Sketch the content as a list first (steps, decisions, branches, who owns each), and check it with Thiago if anything is unclear. The content matters more than the drawing.
3. Write the Standard Import JSON with the sizes, colours and classes above. Use `"Inter"` in the text HTML, `rectangle`/`process`/`decision`/`terminator` shapes with `style.stroke` set to the owner colour and width 4, and `namedShape` for AWS icons.
4. Run `lucid_validate_diagram_specification`, fix every finding, then `lucid_create_diagram_from_specification` (with `use_assisted_layout: false`, since the positions are deliberate).
   To edit an existing tab, use `lucid_run_script`. Read the tab first: Thiago edits by hand, so change only what was asked and never reset his arrowheads, icons or positions. The styling is the same across all his diagrams, so bring line width (3 px; 2 px is the old style), arrowheads and colours in line with this skill whenever you revise an older diagram, and say so. Ask before any other style change. For a larger revision, work in a copied tab (`skills.pages.duplicatePages`) so the original stays untouched. Load `basecanvasediting`, `lines` (label side and position) and `text` (label style) with `lucid_load_script_documentation` rather than guessing the API.
5. Export each page with `lucid_export_document_as_PNG` and look at it next to the examples. Fix crossings, uneven gaps, cramped labels and typos, then export again.
6. **One document per subject, one tab per diagram.** All related diagrams (the architecture, sequence and flow of one system, or every diagram for one client) live in the same Lucid document, each on its own page (tab), titled by what it shows ("Architecture", "Sequence", "Flow"). Name the document "<Context> - <Subject>" ("Portfolio - Serverless integration platform").
   - Before creating anything, search Lucid for the subject's document. If it exists, add the new diagram there as a new tab; never start a separate document for it.
   - Standard Import always creates a new document, so build the diagram there, then copy its page into the subject's document with `lucid_run_script` on that document: `await skills.pages.duplicatePages({ sourceDocumentId: "<new document id>", position: "last" })`, then `skills.pages.setTitle(<page id>, "<Tab name>")`. Export the new tab to check it, and tell Thiago the temporary document can be deleted.

## Putting a diagram on the portfolio

For `mochkai/mochkai-portfolio`:

- Export at about 2x so it stays sharp when zoomed, save it under `public/images/projects/diagrams/` with a kebab-case name, and record its real pixel `width` and `height`.
- Write `alt` as the flow in sentences: who sends what to whom, and what happens on each branch.
- `caption` as "Name — what it shows" ("Webhook and integration processing — step by step").
- `description`: two short paragraphs, the first on what the diagram shows, the second on the part worth noticing.
- Follow the repo's process: a GitHub issue first, then a branch and a pull request.

## Checklist before handing a diagram over

- [ ] The type fits the audience (a flowchart unless the reader is technical).
- [ ] Every colour means what the tables above say, and nothing is coloured for decoration.
- [ ] Large systems: the overview and the detailed diagram use the same layers and colours. Swimlanes: every branch ends, and errors are red pills in the client's lane.
- [ ] AWS resources use the real AWS 2024 icons, all 80 × 80, labelled beside them (below them in flowcharts).
- [ ] Lines are elbow with 6 px rounded corners, 3 px, grey (red for failures), with "Equilateral Arrow" heads, and never cross a shape; every branch is labelled, and no label sits on a line.
- [ ] Flowchart boxes are 160 × 80 (160 × 120 or 240 × 80 when the label needs it) with 4 px outlines and 6 px corners, all text is 8 pt, decisions 160 × 160, gaps 80 px, and branches line up in rows and columns.
- [ ] Every label is two to five words naming the component and the action, with no narration; consistent in case and spell-checked.
- [ ] Text fits its shape: diamonds hold about 15 characters, so put the component in the box before the decision ("API Gateway", then "API key valid?").
- [ ] Nothing from client work (names, people, logos) appears in a public diagram.
- [ ] It is a tab in the subject's existing Lucid document, not a document of its own.
- [ ] Exported, looked at, and compared with the examples.
