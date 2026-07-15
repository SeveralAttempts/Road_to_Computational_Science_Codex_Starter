# Dependency map

Maintain explicit prerequisite edges in this form:

- Topic A -> Topic B: reason

Do not treat this as a decorative graph. Use it to decide when remediation is required.

Initial high-level dependencies:

- Linear algebra -> iterative methods, least squares, optimization, FEM
- Taylor expansion -> numerical differentiation, quadrature error, ODE methods
- ODE theory -> numerical solution of IVPs and boundary-value problems
- Normed and Hilbert spaces -> best approximation, Galerkin, Ritz, FEM
- Graph theory -> combinatorial optimization
- Convex analysis -> KKT and penalty methods
- Formal languages -> compilers and automata

## Expanded prerequisite edges

- Proof methods -> graph theory: induction, contradiction, invariants, and counterexamples.
- Proof methods -> algorithms and complexity: asymptotic statements require quantifiers and bounds.
- Sets, relations, and functions -> automata and formal languages: languages, transitions, equivalence, and closure.
- Single-variable analysis -> Taylor expansions and asymptotics: local approximation and remainder estimates.
- Taylor expansions and asymptotics -> local truncation error: discretization error needs explicit remainder control.
- Multivariable calculus -> continuous optimization: gradients, Jacobians, Hessians, and constrained extrema.
- Linear algebra foundations -> matrix factorizations: direct and least-squares methods require structural matrix knowledge.
- Matrix factorizations -> numerical linear algebra: LU, QR, Cholesky, and SVD determine algorithm choice and stability.
- Matrix factorizations -> least squares: QR and SVD give solution theory and rank-deficient behavior.
- Norms and inner products -> conditioning: forward error, backward error, residuals, and perturbation bounds.
- Floating-point arithmetic -> numerical linear algebra: roundoff and conditioning control practical reliability.
- Floating-point arithmetic -> numerical optimization: stopping criteria and cancellation affect convergence interpretation.
- Error, stability, consistency, convergence -> ODE methods: local error alone does not imply global reliability.
- ODE theory -> ODE IVP methods: existence, uniqueness, and qualitative stability precede discretization.
- Functional-analysis basics -> variational methods and FEM: best approximation and weak formulations need Hilbert-space language.
- Discrete proofs and counting -> graph theory: graph arguments often use induction, extremal reasoning, and invariants.
- Graph theory -> combinatorial optimization: paths, cuts, flows, matchings, and trees are structural inputs.
- Algorithms and data structures -> combinatorial optimization: implementation and complexity depend on graph representations.
- Convex analysis -> continuous optimization and KKT: separation, convexity, and sublevel geometry explain optimality.
- Continuous optimization and KKT -> numerical optimization: algorithms need optimality conditions and constraint handling.
- Automata and formal languages -> compiler foundations: lexical analysis and parsing rely on language classes and grammars.
- Data structures -> compiler foundations: parsing, symbol tables, and intermediate representations require concrete structures.
- Testing numerical code -> reproducible experiments: trustworthy experiments need reference cases and invariants.
- Dimensional analysis -> mathematical modeling: variables and parameters must have units and interpretable scales.
- Model assumptions -> mathematical modeling: every model requires scope, simplifications, and excluded effects.
- ODE, PDE, optimization, probability as applicable -> model classes: model type determines the required mathematics.
- Validation and sensitivity -> mathematical modeling: a model is not exam-ready without checks against data, limiting cases, or qualitative behavior.
- Programming basics -> computer software: OS, compilers, OOP, databases, and software technology require basic program vocabulary.
- Algorithms and data structures -> software complexes: software-system answers need complexity, storage, and interface reasoning.
- Operating systems -> software complexes: processes, interrupts, loading, and resource management shape executable systems.
- Testing, verification, and interfaces -> software-complex reliability: systems must be reasoned about beyond isolated code snippets.

## Ownership rules

- Linear algebra owns vector spaces, linear maps, eigenstructure, orthogonality, and exact matrix theory.
- Numerical linear algebra owns algorithms, conditioning, stability, roundoff, and computational experiments.
- Calculus owns derivatives and extrema as mathematical objects.
- Optimization owns model formulation, constraints, KKT conditions, and optimization algorithms.
- Discrete mathematics owns structures and proof.
- Algorithms owns procedures, complexity, data structures, and implementation behavior.
- ODE theory owns existence, uniqueness, and qualitative behavior.
- Numerical ODE methods own discretization, local/global error, stability regions, and experiments.
- Mathematical modeling owns variables, parameters, assumptions, dimensions, model class, validation, sensitivity, and interpretation.
- Computer software owns operating-system concepts, language translation, linking/loading, databases, OOP, parallel programming, and software engineering.
- Computational experiments own implementation checks, reproducibility, tests, comparison against known cases, and failure-mode demonstrations.

## ID-based dependency map

IDs are defined in `TOPIC_INVENTORY.md`.

### Prerequisite backbone

- P1 -> P2: precise logic and proof language precede set/logic algebra.
- P1 -> D1, D2, D5, C4: official discrete and automata topics require proof fluency.
- P2 -> D1, D2, D5, C4, C8: sets/logic are the language of these topics.
- P3 -> P4, N1, N4, N10, D3, D11: linear algebra is shared by approximation, systems, optimization, and perceptron/Markov models.
- P5 -> P6, N1, N2, N3, N5, N10: Taylor and analysis underlie approximation and numerical error.
- P7 -> P8, N5, N6, D7: ODE foundations precede ODE numerics and optimal control.
- P8 -> N7, N8, N9: PDE basics precede mathematical-physics schemes and variational methods.
- P9 -> N1, N9: Hilbert-space language supports best approximation, Galerkin, Ritz, and FEM.
- P10 -> D11: Markov/game behavior models require probability vocabulary.
- P11 -> C1, C2, C3, C6, C7, C9, C10: software block needs programming and architecture basics.
- P12 -> D4, D5, D8, D10, C10: algorithms/data structures support combinatorial optimization, dynamic programming, and databases.
- P13 -> D3, D4, D7, D8, D10, D11, R1: modeling basics support optimization models, control, games, and referat formulation.

### Numerical methods

- N1 -> N3: interpolation is needed for interpolation-type quadrature.
- N1 -> N9: approximation concepts support variational and FEM methods.
- N5 -> N6: IVP method stability/error language helps introduce difference schemes.
- N5 -> N8: heat-equation schemes reuse time-discretization stability ideas.
- N6 -> N7, N8: approximation/stability/convergence for simple BVP schemes precedes PDE schemes.
- N10 -> D9: nonlinear-equation ideas support penalty and constrained-method discussions.

### Discrete mathematics and modeling

- D5 -> D4: graph structures support TSP, assignment, and graph optimization.
- D5 -> D8: minimax/search questions often depend on graph or algorithmic representations.
- D3 -> D6, D8: linear programming and convex geometry precede KKT and minimax formulations.
- D6 -> D7, D9: KKT/constrained optimization precedes optimal control and penalty methods.
- D10 -> D11: dynamic programming supports game/behavior models when they are formulated recursively.
- C4 -> D11: automata concepts support automata models of games and behavior.

### Computer software

- C1 -> C5: process/loading concepts support translation, linking, and loading.
- C2 -> C5: compilers/interpreters precede object-code generation and linking.
- C3 -> C7: general OOP/parallel vocabulary precedes class/object/inheritance detail.
- C6 -> C9: software technology supports hypermedia and intelligent tutoring systems.
- C4 -> C2: formal languages support compiler and interpreter concepts.

### Referat

- R1 depends on P13 plus sufficient progress in at least one technical cluster: N1-N10, D3-D11, or C1-C10.

## Personalized recovery gates from diagnostic assessment

- G0 -> P1, P2, P3, P5: mathematical objects and notation must be clear before formal repair.
- G1 -> P3, P5, D1, D2, C4: functions, quantifiers, and logic are required for algebra, analysis, and automata.
- G2 -> N1, N4, D3, D6, D11, N7, N8, N9: linear algebra score below 2/3 locks these topics.
- G3 -> N2, N3, N5, N6, N8: analysis/Taylor score below 2/3 locks error-order and ODE/PDE method topics.
- G4 -> N4, N5, N6, N7, N8, N9: numerical reliability vocabulary below 2/3 locks stability/convergence-heavy topics.
- G5 -> N5, D7: ODE foundation below 2/3 locks ODE methods and Pontryagin.
- G6 -> N7, N8, N9: PDE/variational foundation below 2/3 locks Poisson, heat, FEM, Ritz, and Galerkin.
- G7 -> D3, D4, D7, D8, D10, D11, R1: modeling foundation below 2/3 locks serious modeling and referat formulation.

## Diagnostic-risk notes

- Linear algebra is the current blocking failure. Do not activate full numerical linear algebra, least squares, simplex, KKT, FEM, Markov/perceptron, or stability-heavy topics until G2 passes.
- Analysis/Taylor is the second blocking failure. Do not activate numerical differentiation, quadrature, ODE order derivations, or PDE scheme analysis until G3 passes.
- Programming strength is a support tool, not a substitute for mathematical readiness. Implementation may verify reasoning but must not replace manual derivation and theorem hypotheses.
- Proof drills remain active all year: every theorem-based topic must include assumptions, counterexamples, and at least one false intuition.
