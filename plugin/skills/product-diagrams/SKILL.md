---
name: product-diagrams
description: Helps a tester understand any product, its business and its technology through a standard set of formally named diagrams (UML use case, capability map, UML activity, BPMN swimlane, UML sequence, UML state machine, C4 system context, domain glossary), and turns each diagram into test conditions and numbered test points. Use when a tester joins a new product or team, asks to "understand the product", "map the system", "draw the flows", "which diagrams do I need to test this", wants diagrams for onboarding, or wants test ideas derived from flows, states, handovers or integrations, even if they don't say "diagram". Not for charts of data, code architecture design, or drawing one diagram the user has already fully specified.
---

# product-diagrams

Testers who join a product learn it slowly and unevenly: they know the screens but not the business rules, the handovers, the states or the systems behind them, and those gaps become the bugs nobody tested. This skill builds a small set of diagrams, each answering one question about the product, and turns every diagram into test conditions. A diagram that does not change what gets tested is decoration, so every diagram here ends in test points.

Speak to the tester in their language; write the diagrams themselves in English unless they ask otherwise.

## Ground rules

- **Facts only, assumptions marked.** Use what the tester gives you (docs, user stories, screens, recordings, their answers) and what you can read in sources they point to. Anything you infer is an assumption: draw it dashed or tag it `(assumption)`, and add it to the open questions. Inventing a step, a state or an integration produces tests for a product that doesn't exist, which is worse than a gap.
- **No code access is normal.** Diagrams come from product knowledge. If the tester has code or API specs, use them as a source, not as a requirement.
- **Ask once, ask little.** Ask only what the sources don't answer, in one short batch, and continue with marked assumptions for anything still unknown.
- **Formal names.** Every diagram carries its formal type name and the notation it follows (for example "UML 2.5 Activity Diagram"), so a reader can look the notation up.

## Workflow

### 1. Collect and record what is known

Read what the tester provided. Write `product-facts.md` in the output folder with three short lists:

- **Facts**, each with its source (doc name, story ID, screen, "tester said").
- **Assumptions** you are making, and why.
- **Open questions**, each with who could answer it (product owner, developer, support, account manager). Roles are suggestions; you don't know their team.

If the sources leave basics unknown, ask in one batch, and only for what's missing:
1. Who uses the product, and what are their main goals?
2. Which channels or entry points exist (web, mobile, API, voice, back office…)?
3. The two or three flows that matter most to the business.
4. Which other systems or teams take part (payments, CRM, identity, third-party APIs, human operators…)?
5. How does a tester confirm a result really happened (UI, API, database, logs, admin dashboard)?

### 2. Choose the diagrams

Match the set to what is known and what was asked. A tester has limited hours, and a diagram built mostly on assumptions mostly produces tests for a product that may not exist:

- **Narrow question** (one flow, one object's statuses, one integration): draw only the diagrams that answer it, and say in the index which ones you left out and when they would be worth adding.
- **Rich sources** (several flows, roles and systems described): the full set below; drop a diagram only when it clearly doesn't apply (one actor and no external systems needs no swimlane).
- **Thin sources** (a few lines, most of the product unknown): start with the core four (01 use case, 02 capability map, 03 activity of the main flow, 07 system context) plus the open questions. List the other diagrams in the index as "next, once Qn is answered" rather than drawing them on guesses.

If the tester explicitly asks for the full set, draw it whatever the sources. Read `references/catalog.md` for each type before drawing it: it has the frame text, the test technique, typical test points and a Mermaid skeleton.

| # | Diagram (formal name) | Question it answers | Area |
|---|---|---|---|
| 01 | UML Use Case Diagram | Who uses the product, and for what? | Product |
| 02 | Functional Decomposition Diagram (Capability Map) | What can the product do, grouped by area? | Product |
| 03 | UML Activity Diagram | Which paths can the main flow take? | Business |
| 04 | BPMN Swimlane Diagram | Who does each step, and where does work change hands? | Business |
| 05 | UML Sequence Diagram | In what order do the parts talk to each other? | Technology |
| 06 | UML State Machine Diagram | Which states can the main object be in, and what moves it? | Technology |
| 07 | C4 System Context Diagram (Level 1) | Which people and systems does the product depend on? | Technology |
| 08 | Domain Glossary (Ubiquitous Language) | What do the business words mean? | Business |

Pick the purpose of each diagram from the product itself: the activity diagram covers *its* main flow, the state machine *its* main object (an order, a ticket, an account, a session…). Name the purpose in the folder name.

### 3. Draw each diagram and derive its tests

For each diagram, create a folder `NN-<type>-<purpose>/` (lowercase, hyphens, e.g. `03-uml-activity-<main-flow>`) with a `README.md` that follows `references/readme-template.md`. In short, each README has:

1. Title with number, formal name and purpose; goal area; notation.
2. The one question it answers.
3. The diagram as a Mermaid block (renders on GitHub and in VS Code), with numbered test points `T1, T2…` placed on the elements they test, and assumptions drawn dashed.
4. The frame table: **Goal · How to read · Strengths · Limits · When to use**.
5. The test technique it feeds.
6. Derived test conditions: one line per path, branch, transition or handover the diagram shows.
7. The test points table: **Point · What to test · Passes when · How to run it**. "Passes when" must be observable (a value, a state, a record, a message), not "works correctly".
8. When the diagram changes (what that does to the tests), and what you tend to miss without it.
9. Notes for the tester: the assumptions in this diagram and what to confirm.

Derive tests in two passes:

1. **Structure.** Every decision outcome, every valid transition (and the invalid ones worth trying), every lane crossing, every external dependency and its failure. Negative paths are the point: happy paths usually get tested anyway.
2. **Risk lenses.** Structure alone misses the defects that live *between* the boxes. Look at each diagram through these lenses and add a test point wherever one applies to this product; skip a lens that doesn't:
   - **Access:** can a user see or change another user's (or tenant's) data by changing an ID? Is each role's limit enforced on the server, not only hidden in the UI?
   - **Time:** boundaries of every time rule (just before, at, just after), time zones and daylight-saving changes, clocks on different systems, deadlines passing mid-flow.
   - **Concurrency:** two people or processes acting on the same thing at once (double booking, double approval, edit during processing).
   - **Repetition:** double click, retry, duplicate or out-of-order messages and callbacks; the effect must happen once. Include the call that timed out but actually succeeded on the other side: what does the product do while the result is unknown, and how is it reconciled?
   - **Notifications:** for each state change, which message goes to whom, exactly once, with the right content; and what is sent (or not) when the step fails.
   - **Data:** empty, maximum, malformed and boundary values; rounding and currency where money is involved; text that is really code (script in a name shown to staff, a formula such as `=` or `@` at the start of a value that ends up in an exported spreadsheet).
   - **Change in flight:** something that other records depend on changes while they exist: a setting, price, rule, schedule or user is edited or removed while orders, bookings or requests that use it are still open.

If the tester wants images, export with Mermaid CLI when Node is available (`npx -y @mermaid-js/mermaid-cli -i diagram.mmd -o diagram.svg`); ask before installing anything.

### 4. Prioritise

Dozens of test points with no order leave the tester to guess where to start, and they usually start with the easy ones. Write `priorities.md` so the riskiest things get tested first:

1. **Risk table.** Group the test points into risks (a risk is what goes wrong for the business or the user, e.g. "patient charged twice", not a test step). Score each risk on **impact** (H/M/L: money, data exposure, legal, a user blocked) and **likelihood** (H/M/L: new or complex code, many parties, past bugs, timing, an assumption nobody confirmed). One line of reason for each score. Sort by impact, then likelihood.

   | Risk | Impact | Likelihood | Why | Test points |
   |---|---|---|---|---|

2. **Start here.** The 5 to 10 test points to run first, taken from the top risks, with a word on what each needs (data, access, a stub). Point out any that are blocked by an open question.
3. **Permission matrix**, when the product has more than one role: roles as columns, the key actions from the use case diagram as rows, each cell *allowed*, *denied* or *unknown (Qn)*. Every *denied* cell is an access test point; add any that the lenses didn't already produce.

Keep it short: this file is the one a tester opens on their first morning.

### 5. Write the index

Write `README.md` at the root of the output folder:

- What the product is, in two lines, and the sources used.
- A link to `priorities.md` and its "start here" list, near the top.
- A table of the diagrams: number, formal name, purpose, the question, link.
- A traceability table: each test point ID (prefixed with the diagram number, e.g. `03-T4`) against the risk or requirement it covers, when the tester gave requirements or risks.
- The open questions from `product-facts.md`, so the tester can take them to the team.

### 6. Check before handing over

- Every diamond outcome, transition and lane crossing has at least one test point, and each risk lens that applies has at least one.
- Every assumption is dashed or tagged, and listed in the open questions; nothing the text calls an assumption is drawn solid.
- Counts in the text (diamonds, states, test points) match the diagram and the tables.
- Every risk in `priorities.md` points to test points that exist, and every *denied* cell in the permission matrix has an access test point.
- No name, number, endpoint or rule appears that isn't in a source or marked as an assumption.
- Each diagram's formal name and notation are correct for what was drawn (a flowchart with lanes is a swimlane, not a sequence diagram).
- The Mermaid blocks use only the stable syntax in the catalog's conventions, and parse (if Node is available, render them once with Mermaid CLI to be sure).

Then tell the tester, briefly: which diagrams you made, how many test points, and the open questions that matter most.

## Output layout

```
<output-folder>/            default: ./product-diagrams/
├── README.md               index, traceability, open questions
├── product-facts.md        facts with sources, assumptions, open questions
├── priorities.md           risk table, where to start, permission matrix
├── 01-uml-use-case-<purpose>/README.md
├── 02-capability-map-<purpose>/README.md
├── …
└── 08-domain-glossary-<purpose>/README.md
```
