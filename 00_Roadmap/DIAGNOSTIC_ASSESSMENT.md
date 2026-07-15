# Diagnostic assessment plan

Initialization date: 2026-07-15.

## Purpose

The diagnostic pass identifies starting level, not final ability. No topic becomes learned because of this assessment.

## Timing

Run the diagnostic before selecting the first main study topic. Recommended duration: 7 to 10 days.

## Outputs

- A dated diagnostic session log in `08_Sessions/`.
- A row for each assessed area in `00_Roadmap/PROGRESS.md`.
- A remediation list linked to `00_Roadmap/TOPIC_INVENTORY.md`.
- A revised first 8 weeks of `00_Roadmap/52_WEEK_ROADMAP.md` if the diagnostic reveals major gaps.

## Areas and tasks

| Area | Written tasks | Oral tasks | Implementation tasks | Evidence |
|---|---|---|---|---|
| Proof fluency | Prove or disprove 5 short statements involving quantifiers, induction, and counterexamples. | Explain the difference between an example, a proof, and a counterexample. | None. | Error types and missed quantifiers. |
| Linear algebra | Solve systems, characterize rank/nullity, diagonalize where possible, reason about eigenvalues and norms. | Explain basis, linear map, eigenvalue, orthogonality, condition number. | Small matrix operations by hand or simple C# sketch if already comfortable. | Correctness, notation, condition-awareness. |
| Analysis | Limits, continuity, Taylor formula with remainder, sequences, convergence tests. | State hypotheses for key theorems before using them. | Estimate truncation and roundoff error in one simple formula. | Hypothesis tracking and error reasoning. |
| Multivariable calculus | Gradients, Jacobians, Hessians, constrained extrema. | Explain geometric meaning of gradient and Lagrange multipliers. | None unless programming is already easy. | Correct dimensions and assumptions. |
| ODE | Solve basic linear ODEs, classify simple IVPs, discuss existence and uniqueness. | Explain stability of an equilibrium versus numerical stability. | Simulate Euler method for one scalar IVP only if time permits. | Theory/numerics separation. |
| Discrete mathematics | Induction, counting, graph paths/trees/connectivity, simple recurrences. | Explain invariant and graph connectivity. | Implement BFS/DFS only if algorithms are a known strength. | Proof and complexity clarity. |
| Algorithms and systems | Analyze sorting/searching, recursion, asymptotic complexity, memory model basics. | Explain Big-O with upper-bound quantifiers. | Write or review a small tested algorithm in C#. | Complexity and test discipline. |
| Numerical intuition | Floating-point examples, cancellation, conditioning, convergence order from data. | Explain local/global error and conditioning/stability difference. | Compare naive and stable formulas for one example. | Ability to detect numerical failure modes. |
| Mathematical modeling | Given a real process, define variables, parameters, assumptions, equations or relations, units, limiting cases, and validation data. | Explain what the model includes, excludes, and how it could fail. | Optional: sketch a minimal simulation only after the model is clear. | Model formulation, dimensional consistency, validation thinking. |
| Computer software concepts | Explain process states, compiler/interpreter distinction, OOP class/object/inheritance, database models, and testing basics. | Compare system components without relying on one programming language. | Optional: small examples only as vocabulary anchors. | Conceptual readiness for official block III. |

## Scoring rubric

Use 0 to 3 for each area.

| Score | Meaning | Action |
|---|---|---|
| 0 | Cannot start safely. Definitions or prerequisite language missing. | Remediate before dependent topics. |
| 1 | Fragmentary. Can follow examples but cannot reliably reproduce reasoning. | Study topic early with teacher support. |
| 2 | Functional. Solves standard tasks but has gaps under oral pressure or edge cases. | Proceed with review and targeted practice. |
| 3 | Strong. Can explain assumptions, solve variants, and catch common errors. | Use spaced review, not a full relearning block. |

## Diagnostic outcome categories

- Foundation repair: proof, analysis, or linear algebra score below 2.
- Numerics-ready with caution: foundations mostly 2 or 3, but floating-point or conditioning below 2.
- CS repair needed: algorithms, discrete math, or programming below 2.
- Exam-form repair needed: written work acceptable but oral definitions and hypotheses weak.
- Modeling repair needed: cannot define variables, assumptions, dimensions, validation evidence, or limiting cases.
- Software-concepts repair needed: cannot explain OS/language/OOP/database/testing concepts at a conceptual exam level.

## Do not do during diagnostics

- Do not build a full topic chapter.
- Do not mark any topic `Exam-ready`.
- Do not overfit the year plan before the official syllabus is available.
- Do not spawn every subagent. Use only source research and mathematical criticism if diagnostic design changes materially.
