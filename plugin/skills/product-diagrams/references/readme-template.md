# README template for one diagram

Copy the structure; replace every `<placeholder>`. Write the frame text for this product: the catalog gives a starting point, not final wording.

````markdown
# <NN> - <Formal diagram name> - Purpose: <Purpose>

**Goal area:** <Product | Business | Technology> · **Notation:** <e.g. UML 2.5 (OMG)>

> <The one question this diagram answers, about this product>

```mermaid
<diagram, with T-markers and dashed assumptions>
```

| Goal | How to read | Strengths | Limits | When to use |
|---|---|---|---|---|
| <…> | <…> | <…> | <…> | <…> |

**Test technique it feeds:** <technique and the coverage rule>

## Derived test conditions

- <one line per path, branch, transition, handover or dependency the diagram shows>

## How this diagram affects testing

<One or two sentences: what this diagram decides about the test suite.>

| Point | What to test | Passes when | How to run it |
|---|---|---|---|
| T1 | <condition> | <observable result: value, state, record, message> | <technique or tool: UI test, API check, DB query, fault injection, manual> |

**When the diagram changes:** <effect on the tests>

**Without it you tend to miss:** <the defect class>

## Notes for the tester

- <each assumption in this diagram, and who can confirm it>

## Sources

- <documents, stories, screens or people this diagram is based on>
````

# Index template (root README.md)

````markdown
# <Product>: diagrams for testing

<Two lines: what the product is and who uses it.> Sources: <list>. Facts, assumptions and open questions: [product-facts.md](product-facts.md).

| # | Diagram | Purpose | Question | Test points |
|---|---|---|---|---|
| 01 | [UML Use Case Diagram](01-uml-use-case-<purpose>/README.md) | <purpose> | <question> | <n> |

## Traceability

| Test point | Requirement or risk | Diagram |
|---|---|---|
| 03-T2 | <id or short text> | 03 |

## Open questions

| # | Question | Ask | Affects |
|---|---|---|---|
| Q1 | <question> | <role> | 03-T5, 06-T3 |
````
