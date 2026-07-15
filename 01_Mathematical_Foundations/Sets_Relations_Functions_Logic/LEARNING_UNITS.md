# Learning Units: Sets, Relations, Functions, and Logic

Created: 2026-07-15.

Scope: Learning Unit design only. This is not a lesson and not a full study note.

Diagnostic drivers:

- weak formalization of mathematical language;
- confusion between example, proof, and counterexample;
- weak understanding of function as mapping;
- weak understanding of graph of a function;
- need to prepare for linear algebra;
- strong C# programming background that can be used only as a bridge.

## Recommended order

| ID | Title | Goal | Prerequisites | Duration | Status | Level | Completion evidence | Next |
|---|---|---|---|---|---|---:|---|---|
| SRFL-01 | Mathematical objects, notation, examples, and counterexamples | Distinguish objects, notation, claims, examples, proofs, and counterexamples. | None | 1-2 h | Not started | 0 | Correctly classify simple responses as example/proof/counterexample and create one counterexample. | SRFL-02 |
| SRFL-02 | Statements, quantifiers, and implication | Read and write simple `for all`, `exists`, and implication statements. | SRFL-01 | 1-3 h | Not started | 0 | Translate simple quantified statements into words and back. | SRFL-03 |
| SRFL-03 | Sets and set operations | Use membership, subset, union, intersection, difference, and complement. | SRFL-02 | 1-3 h | Not started | 0 | Solve basic set-operation tasks and explain subset claims. | SRFL-04 |
| SRFL-04 | Relations and predicates | Understand relations as structured statements between objects. | SRFL-03 | 1-3 h | Not started | 0 | Identify relation properties in small examples. | SRFL-05 |
| SRFL-05 | Functions as mappings | Understand function as a mapping from allowed inputs to exactly one output. | SRFL-04 | 1-3 h | Not started | 0 | Identify functions and non-functions from examples and explain domain/codomain/range informally. | SRFL-06 |
| SRFL-06 | Graphs of functions and input-output geometry | Connect formulas, tables, and graphs without assuming every graph is a line. | SRFL-05 | 1-3 h | Not started | 0 | Read simple graphs and connect points to input-output pairs. | SRFL-07 |
| SRFL-07 | Proof, disproof, and counterexample drills | Repair the example/proof/counterexample distinction through short tasks. | SRFL-02, SRFL-03 | 1-3 h | Not started | 0 | Prove one simple universal claim and disprove one false claim. | SRFL-08 |
| SRFL-08 | Bridge to vectors, coordinates, and linear algebra | Prepare transition from functions/sets to coordinates, vectors, and systems. | SRFL-05, SRFL-06 | 1-3 h | Not started | 0 | Explain points, coordinate pairs, and simple input-output transformations as preparation for vectors. | P3 first Learning Unit |

## SRFL-01 specification

### Metadata

- ID: SRFL-01
- Title: Mathematical objects, notation, examples, and counterexamples
- Parent topic: Sets_Relations_Functions_Logic
- Status: Not started
- Level: 0
- Estimated duration: 1-2 hours

### Goal

Distinguish mathematical objects, notation, statements, examples, proofs, and counterexamples.

### Prerequisites

None.

### Out of scope

- Full formal logic.
- Set algebra operations beyond minimal examples.
- Linear algebra.
- Numerical methods.
- Long proof theory.

### Expected result

The learner can recognize when a response is only an example, when it is a proof, and when it is a counterexample.

### Short practice design

- Classify short responses as example, proof attempt, or counterexample.
- Turn a vague claim into a statement that can be true or false.
- Produce a counterexample to a simple false universal claim.

### Mini-check

The mini-check must ask the learner to:

1. classify one object, one notation, and one statement;
2. explain why a single example does not prove a universal claim;
3. give a counterexample to a false universal statement;
4. state what evidence would be needed to consider the unit complete.

### Pass evidence

- At least 3 of 4 mini-check tasks are correct.
- The learner explicitly distinguishes example from proof.
- The learner gives a valid counterexample to a false universal claim.

### Knowledge Graph links

- KG-001 Mathematical object
- KG-002 Notation
- KG-003 Statement
- KG-004 Example
- KG-005 Proof
- KG-006 Counterexample

### Exam connection

Prerequisite repair for II.1, II.2, II.5, III.4, and theorem-based numerical-method topics. This unit is not itself official syllabus coverage.

### Next Learning Unit

SRFL-02.

## Programming analogy policy

Programming analogies may be used for:

- predicates as boolean-valued tests;
- functions as controlled input-output mappings;
- types/contracts as a weak analogy for domain restrictions;
- counterexamples as failing tests.

Programming analogies must not replace mathematical definitions or proofs.

## Knowledge Graph seed concepts

- Mathematical object
- Notation
- Statement
- Example
- Proof
- Counterexample
- Function
- Graph of a function

## Related project files

- `00_Roadmap/Current_Focus.md`
- `00_Roadmap/Learning_Unit_Index.md`
- `00_Roadmap/Knowledge_Graph.md`
- `00_Roadmap/Concept_Index.md`
- `09_Templates/LEARNING_UNIT_TEMPLATE.md`
