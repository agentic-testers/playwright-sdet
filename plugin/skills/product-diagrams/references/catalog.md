# Diagram catalog

One section per diagram type. Each gives the frame text to adapt (not copy blindly: rewrite it for the product), the test technique, typical test points, and a Mermaid skeleton. Everything in `<angle brackets>` is a placeholder to replace with the product's own names.

Contents: [01 Use case](#01-uml-use-case-diagram) · [02 Capability map](#02-functional-decomposition-diagram-capability-map) · [03 Activity](#03-uml-activity-diagram) · [04 Swimlane](#04-bpmn-swimlane-diagram) · [05 Sequence](#05-uml-sequence-diagram) · [06 State machine](#06-uml-state-machine-diagram) · [07 C4 context](#07-c4-system-context-diagram-level-1) · [08 Glossary](#08-domain-glossary) · [Conventions](#conventions-for-all-diagrams)

---

## 01 UML Use Case Diagram

- **Notation:** UML 2.5 (OMG) · **Area:** Product
- **Question:** Who uses the product, and for what?
- **Goal:** Show the actors and everything they can do with the product, inside one system boundary.
- **How to read:** Actors stand outside the boundary; use cases sit inside it. «include» means one use case always contains the other; «extend» means it happens only under a condition.
- **Strengths:** Defines scope fast: what is in and out of testing.
- **Limits:** Shows no order, timing or data.
- **When to use:** First, when starting to test a product.
- **Technique:** Use case testing (ISTQB): one test per main flow and per alternative flow.
- **Typical test points:** each actor reaches each of their use cases; each «extend» condition both true and false; an actor tries a use case that isn't theirs (permissions); every entry point or channel reaches the same use case.
- **When it changes:** A new use case means a new suite; a new actor means a new environment, account or access request.
- **Without it you miss:** Scope gaps, such as an actor or channel nobody tests.

```mermaid
flowchart LR
  A1(["Actor: <Primary actor>"])
  A2(["Actor: <Secondary actor>"])
  X1(["System: <External system>"])
  subgraph S["<Product name>"]
    UC1(("<Use case 1>"))
    UC2(("<Use case 2>"))
    UC3(("<Use case 3>"))
    UC4(("<Optional use case>")):::assume
  end
  A1 --- UC1 & UC2
  A2 --- UC3
  UC2 -. «include» .-> UC3
  UC4 -. «extend» .-> UC2
  UC3 --- X1
  T1{{T1}}:::tp -.- UC1
  classDef tp fill:#b3261e,color:#fff,stroke:#fff
  classDef assume stroke-dasharray:6 4,fill:#fff4d6
```

---

## 02 Functional Decomposition Diagram (Capability Map)

- **Notation:** Business architecture practice · **Area:** Product
- **Question:** What can the product do, grouped by area?
- **Goal:** List every capability on one page, grouped by area, down to the level a test can target.
- **How to read:** Left to right: the product, its capability groups, then the details of each group.
- **Strengths:** Shows coverage at a glance and separates variants (customer types, tenants, plans, regions) that need their own tests.
- **Limits:** Shows no flow or interaction.
- **When to use:** To split work into test suites and check coverage.
- **Technique:** Coverage analysis: every leaf needs at least one test.
- **Typical test points:** one test per leaf; each variant (tenant, plan, role, region, language) on its own capabilities; capabilities that must *not* be available to a variant; the sources used to verify results agree with each other.
- **When it changes:** A new leaf or variant adds a card, and every new card needs a test before release.
- **Without it you miss:** Untested capabilities and duplicated suites.

```mermaid
flowchart LR
  P["<Product>"] --> G1["<Capability group 1>"] & G2["<Capability group 2>"] & G3["<Capability group 3>"]
  G1 --> L11["<Capability>"] & L12["<Capability>"]
  G2 --> L21["<Capability>"] & L22["<Capability (variant-specific)>"]
  G3 --> L31["<Capability>"]:::assume
  T1{{T1}}:::tp -.- L11
  classDef tp fill:#b3261e,color:#fff,stroke:#fff
  classDef assume stroke-dasharray:6 4,fill:#fff4d6
```

Use folders or tags in the test suite that match the groups, so a report can say which capability is failing.

---

## 03 UML Activity Diagram

- **Notation:** UML 2.5 (OMG) · **Area:** Business
- **Question:** Which paths can the main flow take?
- **Goal:** Show every path from the start of the flow to each of its ends.
- **How to read:** Filled circle: start. Diamond: decision. Circled dot: end. Labels on arrows are the decision outcomes. A bar splits or joins parallel paths.
- **Strengths:** Every decision gives test cases directly: one per outcome.
- **Limits:** Doesn't show who performs each step (use the swimlane for that).
- **When to use:** To derive functional test cases from a flow.
- **Technique:** Decision / branch coverage: every outcome of every diamond at least once; loops run zero, once and more than once.
- **Typical test points:** each entry point reaches the first step; each outcome of each decision, especially "no", "error" and "timeout"; the user changes their mind or corrects input; a loop back for a second request with no data leaking from the first; cancellation midway.
- **When it changes:** A new diamond or arrow adds at least one test case; a removed arrow means a test to delete.
- **Without it you miss:** The "no" branches, which manual happy-path testing often skips.

```mermaid
flowchart TD
  start((Start)) --> s1["<Step 1>"]
  s1 --> d1{"<Decision?>"}
  d1 -- yes --> s2["<Step 2>"]
  d1 -- no --> s3["<Alternative step>"]
  s2 --> d2{"<Succeeded?>"}
  d2 -- yes --> s4["<Confirm to user>"]
  d2 -- "no / timeout" --> s5["<Fallback or handover>"]
  s3 --> s6["<Assumed step>"]:::assume
  s4 --> d3{"<Anything else?>"}
  d3 -- yes --> s1
  d3 -- no --> fin((End))
  s5 --> fin
  s6 --> fin
  T1{{T1}}:::tp -.- d1
  T2{{T2}}:::tp -.- d2
  classDef tp fill:#b3261e,color:#fff,stroke:#fff
  classDef assume stroke-dasharray:6 4,fill:#fff4d6
```

---

## 04 BPMN Swimlane Diagram

Also called a cross-functional flowchart.

- **Notation:** BPMN 2.0 (OMG) lanes · **Area:** Business
- **Question:** Who does each step, and where does work change hands?
- **Goal:** Show which party (person, team or system) performs each step, and where work passes between parties.
- **How to read:** Each lane is one party. An arrow that crosses lanes is a handover.
- **Strengths:** Makes handovers visible; handovers are where business flows break most.
- **Limits:** Grows wide quickly for long flows; keep it to one flow.
- **When to use:** When more than one party or system takes part in a flow.
- **Technique:** Integration testing at each lane crossing.
- **Typical test points:** at each handover, the data that crosses is complete and unchanged; the receiver handles success, rejection and no answer; nothing is sent twice; the sender learns the real outcome; the handover to a human keeps the context.
- **When it changes:** A new lane (system or team) adds handovers and a new test-environment dependency.
- **Without it you miss:** Defects between teams, where each side believes the other handles the case.

```mermaid
flowchart LR
  subgraph L1["<Party 1, e.g. end user>"]
    a1["<Request>"]
    a4["<Receives outcome>"]
  end
  subgraph L2["<Party 2, the product>"]
    a2["<Validate and forward>"]
    a5["<Handover to person>"]:::assume
  end
  subgraph L3["<Party 3, external system>"]
    a3["<Process>"]
  end
  a1 --> a2 --> a3
  a3 -- result --> a2
  a2 --> a4
  a3 -- failure --> a5
  T1{{T1}}:::tp -.- a2
  classDef tp fill:#b3261e,color:#fff,stroke:#fff
  classDef assume stroke-dasharray:6 4,fill:#fff4d6
```

---

## 05 UML Sequence Diagram

- **Notation:** UML 2.5 (OMG) · **Area:** Technology
- **Question:** In what order do the parts talk to each other?
- **Goal:** Show the message order for one important scenario, including its failure path.
- **How to read:** Columns are participants. Solid arrows are requests; dashed arrows are replies. `alt` boxes are alternative paths. Numbers give the order.
- **Strengths:** Shows where to mock, what to assert on the network, and where timeouts happen.
- **Limits:** One scenario per diagram; it doesn't show every case.
- **When to use:** When writing integration tests or choosing mocks.
- **Technique:** Message-level checks and fault injection.
- **Typical test points:** each request carries the right data, exactly once; no success shown to the user before the success reply; each dependency returns an error and times out; retries don't duplicate the effect; order-sensitive steps can't run out of order.
- **When it changes:** A new or reordered message breaks mocks and order assertions; review them with every integration change.
- **Without it you miss:** Race conditions, early success messages and duplicate calls.

```mermaid
sequenceDiagram
  autonumber
  actor U as <User>
  participant P as <Product>
  participant X as <External system>
  U->>P: <request>
  P->>X: <call with data>
  alt success
    X-->>P: <ok + result>
    P-->>U: <confirmation>
  else error or timeout
    X-->>P: <error / no reply>
    P-->>U: <fallback message>
  end
  Note over P,X: T1 · exactly one call, right data
```

---

## 06 UML State Machine Diagram

- **Notation:** UML 2.5 (OMG) · **Area:** Technology
- **Question:** Which states can the main object be in, and what moves it between them?
- **Goal:** Show every state of one object (order, ticket, account, session, payment…) and the events that change it.
- **How to read:** Boxes are states. Arrows are transitions; the text on an arrow is the event that triggers it (with a guard in brackets, if any).
- **Strengths:** Every transition becomes a test, so no state is forgotten.
- **Limits:** Shows nothing about external systems.
- **When to use:** When the product moves an object through many states.
- **Technique:** State transition testing (ISTQB): cover every valid transition, then try the invalid ones.
- **Typical test points:** each valid transition once; invalid transitions (skipping a required state, acting on a closed object) are rejected; the same event twice doesn't double the effect; the object never gets stuck; events that each state must ignore.
- **When it changes:** Each new state needs its valid transitions covered and a list of the events it must ignore.
- **Without it you miss:** Illegal jumps, stuck objects, and actions allowed after they should be closed.

```mermaid
stateDiagram-v2
  state "Waiting (assumption)" as Waiting
  [*] --> Created
  Created --> InProgress: <event>
  InProgress --> Waiting: <event> [<guard>]
  Waiting --> InProgress: <event>
  InProgress --> Completed: <event>
  InProgress --> Failed: <error event>
  Failed --> InProgress: <retry>
  Completed --> [*]
  note right of Waiting: T3 · INVALID: Waiting → Completed must be rejected
```

In the README, add a **state × event table**: every state as a row, every event as a column, each cell *moves to X*, *refused*, *ignored* or *unknown (Qn)*. It is the systematic way to find the invalid transitions; the diagram only shows the valid ones. Mark the invalid transitions worth testing in a note (Mermaid has no crossed-out arrow). Mark assumed states with `(assumption)` in the state name, as above, rather than with styling, which older renderers ignore in state diagrams. For each transition, the README says which notification (if any) it sends.

---

## 07 C4 System Context Diagram (Level 1)

- **Notation:** C4 model (Simon Brown) · **Area:** Technology
- **Question:** Which people and systems does the product depend on?
- **Goal:** Show the product as one box, the people who use it, and the external systems around it.
- **How to read:** People at the top; the product in the middle; external systems around it. Each arrow says what passes between them.
- **Strengths:** Shows responsibility boundaries and integration points; the basis of the test-environment plan.
- **Limits:** High level; no internals.
- **When to use:** First meeting with developers, and when planning test environments.
- **Technique:** Environment and dependency checklist: for each dependency, decide real, stubbed or missing in each environment.
- **Typical test points:** each dependency is reachable in the test environment (health check before a run); each one failing or slow; nothing a test run sends reaches a real person or account (messages, payments, documents go to sandboxes or test accounts, and test data is synthetic); data isolation between tenants or users where it applies; the sources used to verify results (database, API, admin UI, logs) agree.
- **When it changes:** A new external system means new mocks, test accounts and failure tests.
- **Without it you miss:** Tests that pass locally and fail in staging because a dependency was never listed.

Mermaid's own `C4Context` type is still experimental and renders badly or not at all in many viewers, so draw the C4 notation with a flowchart: people, the product, and external systems as differently styled boxes, each labelled with its C4 element type. The formal name stays in the README title.

```mermaid
flowchart TB
  user["Person: <User type><br/><what they do>"]:::person
  prod["Software system: <Product><br/><one-line purpose>"]:::system
  ext1["External system: <External system 1><br/><role>"]:::ext
  ext2["External system: <External system 2> (assumption)"]:::assume
  user -- "<uses via channel>" --> prod
  prod -- "<calls / sends>" --> ext1
  prod -- "<reads / writes>" --> ext2
  T1{{T1}}:::tp -.- ext1
  classDef person fill:#e8eefc,stroke:#3257a8
  classDef system fill:#e2f0f0,stroke:#0b6b72
  classDef ext fill:#f1f2f4,stroke:#6b7280
  classDef tp fill:#b3261e,color:#fff,stroke:#fff
  classDef assume stroke-dasharray:6 4,fill:#fff4d6
```

Use `C4Context` only if the tester confirms their viewer renders it.

---

## 08 Domain Glossary

- **Notation:** Ubiquitous language (Domain-Driven Design) · **Area:** Business
- **Question:** What do the business words mean?
- **Goal:** One meaning per term, so tests, bug reports and conversations with the team use the same words.
- **Format:** A table (Term · Meaning · Synonyms or variants · Source), optionally with a concept map that clusters related terms.
- **Strengths:** Removes ambiguity behind "works as expected" disagreements.
- **Limits:** No behaviour; it supports the other diagrams.
- **When to use:** From day one, and whenever two people use one word differently.
- **Technique:** Supports test naming, oracles and test data: variants and synonyms of a term become test data.
- **When it changes:** A changed meaning means reviewing every test, rubric or dataset that uses the term.
- **Without it you miss:** Bugs that are really two definitions of the same word.

Write inferred relations between terms as dashed links, and say that they are inferred.

---

## Conventions for all diagrams

- **Test points:** red markers `T1, T2…` numbered per diagram, attached to the element they test (`classDef tp fill:#b3261e,color:#fff`). In sequence and state diagrams, use a `Note`.
- **Assumptions:** dashed outline and light yellow fill (`classDef assume stroke-dasharray:6 4,fill:#fff4d6`), or `(assumption)` in the label where styling isn't possible. Each one is also listed in the README notes and the open questions.
- **Stable syntax:** diagrams are read in GitHub, VS Code and wikis with different Mermaid versions, so use only `flowchart`, `sequenceDiagram` and `stateDiagram-v2` (plus `erDiagram` if a data model helps). No emoji, no `C4Context`, no newer shapes such as `(((…)))` or `@{ shape: … }`. Quote any label that contains punctuation, brackets or `<br/>`.
- **Size:** about 7 to 15 elements per diagram. If it grows past that, split it by scenario or by area, and number the parts (`03a`, `03b`).
- **Names:** the product's own words, as in the glossary. Avoid internal code names unless the team uses them.
