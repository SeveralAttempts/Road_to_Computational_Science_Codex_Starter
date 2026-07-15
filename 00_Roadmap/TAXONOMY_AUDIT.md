# Taxonomy audit

Initialization date: 2026-07-15.

## Syllabus status

The official entrance-exam syllabus is not present in the repository at initialization time.

The current repository contains only a high-level starter taxonomy:

- linear algebra;
- mathematical analysis;
- ODE;
- discrete mathematics;
- algorithms and systems;
- numerical methods;
- optimization;
- formal languages, compilers, and automata;
- C# implementation practice;
- research orientation.

Because the official syllabus is absent, this audit cannot claim complete syllabus coverage. The inventory in `TOPIC_INVENTORY.md` is therefore provisional. It maps the visible starter taxonomy to folders and future documents, and it reserves a field for exact syllabus-item identifiers once the official document is provided.

## What can be audited now

- The starter taxonomy is appropriate for computational-science preparation.
- The main dependency families are plausible: analysis and linear algebra before numerical methods; Hilbert-space ideas before approximation and FEM; graph theory before combinatorial optimization; convex analysis before KKT and penalty methods; automata and formal languages before compiler foundations.
- The current repository avoids premature topic completion and supports gradual growth.
- The agent roles are well separated: source verification, mathematical criticism, teaching, examination, implementation, and research mentoring.

## What cannot be audited yet

- Exact coverage of entrance-exam items.
- Whether probability, statistics, PDE, functional analysis, or mathematical modeling are mandatory rather than optional.
- Whether programming-language requirements are specifically C#, general algorithms, systems programming, or scientific-computing practice.
- Required depth of proofs versus applied problem solving.
- Required source editions, official textbooks, or department-specific notation.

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
- Floating-point arithmetic and reproducible numerical experiments.
- Basic software engineering for numerical work: tests, reference cases, documentation, and versioned experiments.

## Duplication risks

- Linear algebra may be repeated in numerical linear algebra unless the first pass focuses on theory and the second on algorithms, conditioning, and stability.
- Optimization may duplicate multivariable calculus unless calculus covers unconstrained extrema only and optimization handles convexity, constraints, KKT, and algorithms.
- ODE theory may duplicate numerical ODE methods unless theory covers existence, uniqueness, qualitative behavior, and stability concepts while numerics covers discretization and error.
- Discrete mathematics may duplicate algorithms unless discrete math covers structures and proof while algorithms covers procedures, complexity, and data structures.
- Formal languages may duplicate compiler material unless automata/grammar theory is separated from parsing, semantic analysis, and implementation.

## Audit decisions

- Keep the taxonomy broad but not exhaustive until the official syllabus is provided.
- Use topic folders as durable anchors, but create full topic files only when study begins.
- Maintain `TOPIC_INVENTORY.md` as the central mapping layer between syllabus items, folders, and future documents.
- Maintain sources separately from topic notes to prevent unverified bibliography from spreading through the knowledge base.

## Unresolved questions

- What is the exact official entrance-exam syllabus?
- Which institution, program, and year does the syllabus correspond to?
- Is the exam written, oral, computational, or mixed?
- Are there mandatory programming languages or software tools?
- Are probability, PDE, FEM, mathematical physics, or machine learning included?
