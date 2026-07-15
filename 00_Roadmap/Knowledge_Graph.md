# Knowledge graph

Last updated: 2026-07-15.

Purpose: human-readable graph of concepts and typed relationships.

This file is distinct from `DEPENDENCY_MAP.md`. The Dependency Map is for safe sequencing. This Knowledge Graph is for conceptual relationships.

## Relationship types

- represents
- has-target
- illustrates
- refutes
- contrasts-with
- generalizes
- specializes
- applies-to
- used-in

## Nodes

| ID | Concept | Brief definition | Familiarity | Level | Linked file |
|---|---|---|---|---:|---|
| KG-001 | Mathematical object | An entity under discussion in mathematics, such as a number, set, function, vector, or statement. | Not started | 0 | `01_Mathematical_Foundations/Sets_Relations_Functions_Logic/LEARNING_UNITS.md` |
| KG-002 | Notation | A symbolic way to refer to mathematical objects or relationships. | Not started | 0 | `01_Mathematical_Foundations/Sets_Relations_Functions_Logic/LEARNING_UNITS.md` |
| KG-003 | Statement | A claim that can be true or false in a given mathematical context. | Not started | 0 | `01_Mathematical_Foundations/Sets_Relations_Functions_Logic/LEARNING_UNITS.md` |
| KG-004 | Example | A concrete instance illustrating a definition or claim. | Not started | 0 | `01_Mathematical_Foundations/Sets_Relations_Functions_Logic/LEARNING_UNITS.md` |
| KG-005 | Proof | A valid argument establishing a claim under stated assumptions. | Not started | 0 | `01_Mathematical_Foundations/Sets_Relations_Functions_Logic/LEARNING_UNITS.md` |
| KG-006 | Counterexample | A concrete case that disproves a universal claim. | Not started | 0 | `01_Mathematical_Foundations/Sets_Relations_Functions_Logic/LEARNING_UNITS.md` |
| KG-007 | Function | A mapping assigning each allowed input exactly one output. | Not started | 0 | `01_Mathematical_Foundations/Sets_Relations_Functions_Logic/LEARNING_UNITS.md` |
| KG-008 | Graph of a function | A geometric representation of input-output pairs of a function. | Not started | 0 | `01_Mathematical_Foundations/Sets_Relations_Functions_Logic/LEARNING_UNITS.md` |

## Edges

| From | Relationship | To | Basis |
|---|---|---|---|
| KG-002 Notation | represents | KG-001 Mathematical object | Notation names or represents mathematical objects. |
| KG-005 Proof | has-target | KG-003 Statement | A proof establishes a statement under assumptions. |
| KG-004 Example | contrasts-with | KG-005 Proof | A single example usually does not prove a universal statement. |
| KG-006 Counterexample | refutes | KG-003 Statement | A counterexample can refute a universal statement. |
| KG-007 Function | used-in | KG-008 Graph of a function | A function graph represents input-output pairs. |

## Mermaid overview

```mermaid
flowchart TD
  O["Mathematical object"] <-- "represents" --> N["Notation"]
  P["Proof"] -->|"has-target"| S["Statement"]
  E["Example"] -. "contrasts-with" .- P
  CE["Counterexample"] -->|"refutes"| S
  F["Function"] -->|"used-in"| G["Graph of a function"]
```

## Unconfirmed relationships

None yet.
