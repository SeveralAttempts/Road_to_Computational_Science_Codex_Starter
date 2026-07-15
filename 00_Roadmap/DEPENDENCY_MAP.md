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

## Ownership rules

- Linear algebra owns vector spaces, linear maps, eigenstructure, orthogonality, and exact matrix theory.
- Numerical linear algebra owns algorithms, conditioning, stability, roundoff, and computational experiments.
- Calculus owns derivatives and extrema as mathematical objects.
- Optimization owns model formulation, constraints, KKT conditions, and optimization algorithms.
- Discrete mathematics owns structures and proof.
- Algorithms owns procedures, complexity, data structures, and implementation behavior.
- ODE theory owns existence, uniqueness, and qualitative behavior.
- Numerical ODE methods own discretization, local/global error, stability regions, and experiments.
