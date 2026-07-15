# Taxonomy audit

Initialization date: 2026-07-15.

## Syllabus status

The official entrance-exam syllabus was provided by the user on 2026-07-15 and is now stored in `07_Sources/OFFICIAL_SYLLABUS.md`.

The controlling exam blocks are:

- I. Численные методы;
- II. Дискретная математика и математическое моделирование;
- III. Математическое обеспечение ЭВМ;
- special-discipline referat requirements.

`SYLLABUS_MAP.md` now maps every provided exam item to a repository topic and future document. External verification of the public admissions source has not yet been performed.

## What can be audited now

- Exact provided syllabus items are represented in `SYLLABUS_MAP.md`.
- The previous generic taxonomy has been corrected: PDE schemes, optimal control, minimax, dynamic programming, expert systems, multimedia/hypermedia, and DBMS are now explicit.
- Mathematical modeling and computer software are now first-class ownership areas rather than late integration themes.
- The 52-week plan is interleaved and gated rather than a long sequence of isolated blocks.
- University-provided literature is recorded in `SOURCE_REGISTRY.md` with `Provided bibliography` status.

## What cannot be audited yet

- Whether the pasted syllabus exactly matches the current public admissions page.
- Actual exam depth, frequency, and style without past or sample questions.
- Whether the listed literature editions and URLs are currently accessible.
- Which referat topics are strategically strongest for the target admissions committee.

## Missing prerequisite areas to make explicit

- Proof technique: quantifiers, induction, contradiction, epsilon arguments, invariants, counterexamples.
- Sets, relations, functions, equivalence relations, orders.
- Complex numbers and elementary analytic geometry.
- Calculus foundations: limits, continuity, differentiability, Taylor formula with remainder, sequences and series.
- Multivariable calculus: gradients, Jacobians, Hessians, constrained extrema.
- Matrix factorizations: LU, QR, Cholesky, SVD, spectral decomposition.
- Norms, inner products, condition numbers, and error propagation.
- Basic probability and statistics if the exam or later research work includes stochastic models, Monte Carlo, data analysis, or uncertainty.
- PDE and variational formulations if FEM is in scope.
- Dimensional analysis, assumptions, validation, and sensitivity for mathematical modeling.
- OS, compilers, linking/loading, databases, OOP, parallel programming, and software-engineering vocabulary for block III.
- Floating-point arithmetic and reproducible numerical experiments.
- Basic software engineering for numerical work: tests, reference cases, documentation, and versioned experiments.

## Duplication risks

- Linear algebra may be repeated in numerical linear algebra unless the first pass focuses on theory and the second on algorithms, conditioning, and stability.
- Optimization may duplicate multivariable calculus unless calculus covers unconstrained extrema only and optimization handles convexity, constraints, KKT, and algorithms.
- ODE theory may duplicate numerical ODE methods unless theory covers existence, uniqueness, qualitative behavior, and stability concepts while numerics covers discretization and error.
- Discrete mathematics may duplicate algorithms unless discrete math covers structures and proof while algorithms covers procedures, complexity, and data structures.
- Formal languages may duplicate compiler material unless automata/grammar theory is separated from parsing, semantic analysis, and implementation.
- Mathematical modeling may be swallowed by numerical methods unless model formulation, assumptions, dimensions, validation, and interpretation remain explicit.
- C# implementation practice may distract from block III unless it is kept as a practice vehicle rather than the official target.

## Audit decisions

- Treat `SYLLABUS_MAP.md` as the controlling scope file.
- Use topic folders as durable anchors, but create full topic files only when study begins.
- Maintain `TOPIC_INVENTORY.md` as the central mapping layer between syllabus items, folders, and future documents.
- Maintain sources separately from topic notes to prevent unverified bibliography from spreading through the knowledge base.
- Keep the plan interleaved across the three official blocks.

## Unresolved questions

- Does the pasted syllabus match the current public admissions page?
- Which institution/program year and exam format should be recorded as metadata?
- Are there past or sample exam questions?
- Are any programming languages or software tools mandatory in practice?
- How much detail is expected for older/broader block III topics such as expert systems, hypermedia, and CASE technology?
- What referat direction best supports both admissions and long-term research preparation?
