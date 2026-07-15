# Recovery plan

Created: 2026-07-15.

Scope: curriculum redesign after diagnostic assessment. No teaching content.

## Diagnostic profile

| Area | Diagnostic score | Interpretation |
|---|---:|---|
| Mathematical language, sets, logic | 1.5 / 3 | Basic intuition exists, but formal statements, quantifiers, proof versus example, and counterexample use are unstable. |
| Linear algebra | 0.5 / 3 | Critical gap. Vectors, matrix-vector multiplication, independence, determinant meaning, and systems need reconstruction. |
| Functions and analysis | 1 / 3 | Basic function evaluation and derivative memory exist, but graph meaning, derivative/integral meaning, limits, sequences, and series are weak. |
| Algorithms, programming, software | 2.5 / 3 | Strongest area. Can be used as an anchor for examples, implementation, and systems topics. |
| Graphs and discrete intuition | 1.5-2 / 3 | Basic graph vocabulary exists; tree and proof structure need repair. |

## Gap classification

### Critical gaps

| Gap | Why it is critical | Dependent topics | If skipped |
|---|---|---|---|
| Vectors, matrices, systems of linear equations | The numerical-methods block, least squares, iterative methods, conditioning, simplex method, KKT, perceptron models, and PDE discretizations all use linear algebra. | P3, P4, N1, N4, N6-N9, D3, D6, D11 | Later topics become symbol manipulation without meaning; convergence, conditioning, and approximation cannot be understood. |
| Function concept, graph interpretation, derivative/integral meaning | Numerical differentiation, quadrature, interpolation, nonlinear equations, ODEs, Taylor formula, and modeling require functions as objects, not just formulas. | P5, N1-N3, N5, N10, P7, P8 | Numerical methods become recipes; error estimates and model equations are not interpretable. |
| Mathematical language and proof discipline | The exam includes theorem statements and conditions: convergence, stability, Cantor-Bernstein, Post, KKT, Bellman, Pontryagin. | P1, P2, D1, D2, D5, N4-N9, D6-D10 | Examples may be mistaken for proofs; theorem hypotheses will be missed in oral answers. |
| Error, approximation, and limiting thinking | Numerical methods require local/global error, truncation/roundoff, stability, convergence, and conditioning. | P4, P5, N2-N9 | Computed answers may look plausible while the method is invalid or unstable. |

### Substantial gaps

| Gap | Why it matters | Dependent topics | If skipped |
|---|---|---|---|
| Graphs, trees, discrete proofs | The official syllabus contains graph theory, tree coding, planarity, coloring, graph optimization, automata, and algorithms. | D4, D5, C4, D11 | Discrete block becomes memorized terminology without proof or algorithmic structure. |
| Convexity and constrained optimization foundations | Linear programming, KKT, penalty methods, minimax, and optimal control need convex/geometric language. | D3, D6-D9 | Optimization topics become disconnected formulas; KKT and penalty methods are unsafe. |
| ODE foundations | ODE numerics and Pontryagin principle depend on IVP meaning, systems, stability, and qualitative behavior. | P7, N5, N6, D7 | Runge-Kutta and multistep methods cannot be assessed beyond recipe level. |
| PDE and variational prerequisites | Difference schemes for Poisson/heat equations and FEM require boundary conditions, weak/variational ideas, and stability language. | P8, P9, N7-N9 | PDE/FEM topics become too advanced too quickly and likely collapse near the end. |

### Secondary gaps

| Gap | Why it matters | Dependent topics | If skipped |
|---|---|---|---|
| Formal definitions for software concepts | The user has strong practical experience but exam answers need concise conceptual definitions. | C1-C10 | Software block may be underprepared orally despite professional background. |
| Database historical models, expert systems, hypermedia, CASE | These are older syllabus topics, likely conceptual rather than mathematically deep. | C8-C10, C9, C6 | Some oral questions may be weak, but they should not displace math recovery. |
| Probability and Markov basics | Needed for Markov/game/behavior models and possibly referat. | P10, D11 | D11 will require a late bridge, but it is not the first bottleneck. |

## Personalized strategy

The learner is a strong .NET/software engineer with weak retained mathematics. Therefore:

- use programming and algorithmic intuition as scaffolding;
- begin with functions, mappings, vectors, and systems as executable/geometric objects;
- postpone theorem-heavy numerical methods until the minimum safe base is met;
- keep software block active as low-cost maintenance rather than a main recovery burden;
- introduce graph/discrete topics early because the learner already has partial intuition;
- do not start official numerical methods until linear algebra and function/analysis gates pass.

## Minimum mathematical base before numerical methods

It is safe to begin official numerical methods only after the learner can:

1. Read and write basic quantified statements: for all, exists, implication, subset, counterexample.
2. Define function, domain, codomain/range informally, graph, composition, and inverse when applicable.
3. Interpret derivative as local rate/slope and integral as accumulation/area at a conceptual level.
4. Solve 2x2 and 3x3 linear systems by elimination.
5. Add and scale vectors; compute dot products; interpret vectors geometrically.
6. Multiply matrix by vector and explain it as a linear transformation or system operation.
7. Explain linear dependence, rank intuition, determinant zero, and why unique solutions can fail.
8. Use basic norms and distance; distinguish residual error from solution error at a conceptual level.
9. Use Taylor formula at least to first and second order with a rough meaning of remainder.
10. Explain algorithmic iteration, stopping criterion, and convergence in plain language.

Minimum gate target: P1, P2, P3, P4, P5 at score at least 2/3 before N1-N4; P7 at score at least 2/3 before N5; P8/P9 before N7-N9.

## Recovery topics and workload

| ID | Topic | Priority | Study hours | Practice hours | Reviews | Notes |
|---|---|---:|---:|---:|---:|---|
| R0 | Mathematical orientation: objects, notation, reading formulas | Critical | 4 | 3 | 3 | Short bridge before formal topics. |
| P1 | Proof methods and mathematical language | Critical | 10 | 10 | 5 | Focus on examples vs proofs, counterexamples, quantifiers. |
| P2 | Sets, relations, functions, and logic | Critical | 14 | 14 | 5 | Must include functions and graph interpretation. |
| P3 | Linear algebra foundations | Critical | 42 | 50 | 10 | Largest first bottleneck; include systems, basis, rank, nullspace, linear maps, eigenvectors, orthogonality, projections, visual and computational practice. |
| P4 | Norms, inner products, conditioning | Critical | 14 | 18 | 6 | Bridge from linear algebra to numerical reliability. |
| P5 | Single-variable analysis and Taylor formula | Critical | 32 | 36 | 10 | Rebuild meaning of derivative, integral, limit, sequence, Taylor theorem with remainder, asymptotics, convergence. |
| P7 | ODE foundations | Critical | 16 | 18 | 5 | Needed before Runge-Kutta and optimal control. |
| P12 | Algorithms/data structures repair for math use | High | 6 | 8 | 3 | Leverage professional background; focus trees, recurrences, graph traversals. |
| D5-lite | Graphs and trees foundation | High | 10 | 14 | 4 | Start early, deeper graph theory later. |
| P6 | Multivariable calculus and convexity bridge | High | 18 | 20 | 5 | After P3/P5; needed for optimization. |
| P13 | Mathematical modeling basics | High | 8 | 10 | 4 | Variables, assumptions, dimensions, validation. |
| C-maint | Software exam vocabulary maintenance | Medium | 8 | 6 | 4 | Low-cost because of strong background. |
| P8 | PDE and mathematical-physics basics | High | 14 | 14 | 4 | Only after ODE/calculus base. |
| P9 | Hilbert-space and variational basics | High | 12 | 12 | 4 | Needed for best approximation and FEM. |
| P10 | Probability and Markov basics | Medium | 8 | 10 | 3 | Can wait until D11 lane. |

## Official syllabus topics and personalized workload

These estimates assume the recovery gates above are respected. If a prerequisite gate fails, the topic hours must not be consumed by pushing ahead; they shift into remediation.

| ID | Topic | Priority | Study hours | Practice hours | Reviews |
|---|---|---:|---:|---:|---:|
| N1 | Interpolation and approximation | Critical | 18 | 24 | 6 |
| N2 | Numerical differentiation | Critical | 8 | 12 | 4 |
| N3 | Numerical quadrature | Critical | 12 | 16 | 5 |
| N4 | Iterative numerical linear algebra | Critical | 18 | 24 | 6 |
| N5 | Numerical ODE IVP methods | Critical | 20 | 26 | 6 |
| N6 | Difference schemes for ODE BVP | Critical | 14 | 18 | 5 |
| N7 | Elliptic PDE difference schemes | High | 14 | 18 | 5 |
| N8 | Parabolic PDE difference schemes | High | 14 | 18 | 5 |
| N9 | Variational and FEM methods | High | 16 | 18 | 5 |
| N10 | Nonlinear equations | Critical | 10 | 14 | 5 |
| D1 | Set algebra and cardinality | Critical | 8 | 10 | 4 |
| D2 | Boolean algebra and Post theorem | High | 10 | 12 | 4 |
| D3 | Linear programming and simplex | Critical | 14 | 18 | 5 |
| D4 | Combinatorial optimization problems | High | 12 | 16 | 4 |
| D5 | Graph theory and graph optimization | Critical | 20 | 26 | 6 |
| D6 | Convex nonsmooth KKT | High | 14 | 16 | 5 |
| D7 | Optimal control and Pontryagin principle | High | 14 | 14 | 4 |
| D8 | Minimax and optimal search algorithms | Medium | 10 | 12 | 4 |
| D9 | Penalty methods | High | 10 | 12 | 4 |
| D10 | Dynamic programming | High | 10 | 14 | 4 |
| D11 | Learning, game, automata, and Markov models | Medium | 12 | 12 | 4 |
| C1 | Operating systems foundations | Medium | 5 | 4 | 3 |
| C2 | Programming languages, compilers, interpreters | Medium | 6 | 5 | 3 |
| C3 | OOP and parallel programming foundations | Medium | 5 | 4 | 3 |
| C4 | Formal languages and finite automata | High | 10 | 12 | 4 |
| C5 | Translation, linking, loading, interlanguage interfaces | Medium | 6 | 5 | 3 |
| C6 | Software engineering, testing, verification | Medium | 5 | 5 | 3 |
| C7 | Object-oriented programming model | Low | 3 | 3 | 2 |
| C8 | Expert systems and knowledge representation | Medium | 6 | 4 | 3 |
| C9 | Multimedia, hypermedia, intelligent tutoring systems | Low | 3 | 2 | 2 |
| C10 | Database systems foundations | Medium | 6 | 5 | 3 |
| R1 | Special-discipline referat | Critical | 18 | 16 | 5 |

Software hours are intentionally lighter because the diagnostic indicates professional strength there. The saved time is reallocated to linear algebra, analysis, proof language, and numerical reliability.

## First 20-week recovery route

| Week | Main recovery goal | Practice emphasis | Maintenance lane | Gate |
|---|---|---|---|---|
| 1 | SRFL-01 -> G0 check -> begin SRFL-02 only if G0 passes | Translate statements; prove tiny claims; find counterexamples | Software vocabulary 30 minutes | G0 check |
| 2 | P2: sets, functions, mappings, graphs | Function tables, graphs, domain/range, set operations | Algorithmic notation | P1 early check |
| 3 | P2 + P3 bridge: coordinates, points, vectors | Vector arithmetic, distance, geometric pictures | Graph/tree vocabulary | P2 check |
| 4 | P3: systems of equations and elimination | 2x2/3x3 systems, geometric interpretation | OS/compiler oral definitions | P3 partial check |
| 5 | P3: matrices and matrix-vector multiplication | Linear transformations, systems, manual checks | Big-O precision | P3 partial check |
| 6 | P3: span, basis, independence | Construct examples and counterexamples | Trees/graphs | P3 partial check |
| 7 | P3: rank, nullspace, determinant meaning | Unique/no/infinite solution cases | Formal languages vocabulary | P3 partial check |
| 8 | P3: orthogonality, projections, least-squares preview | Dot products, projections, geometric residuals | OOP/DB oral definitions | P3 partial check |
| 9 | P3: eigenvalues/eigenvectors and linear maps | Simple 2x2 examples, geometric meaning | Testing/verification vocabulary | P3 gate attempt |
| 10 | P5: functions, limits intuition, sequences | Graph reading, limit examples, sequence behavior | Graph traversals | P5 partial check |
| 11 | P5: continuity, derivative meaning | Slopes, rates, local linearization | Software maintenance | P5 partial check |
| 12 | P5: integral meaning and accumulation | Areas, sums, accumulation | No new software topics | P5 partial check |
| 13 | P5: Taylor theorem with remainder | First/second-order approximations, remainder intuition | C4 vocabulary | P5 partial check |
| 14 | P5: asymptotics and convergence | Sequences, series intuition, Big-O quantifiers | D5 graph vocabulary | P5 gate attempt |
| 15 | P4: norms, residuals, forward/backward error | Compute norms, compare residual vs solution error | C1/C2 oral refresh | P4 partial check |
| 16 | P4: conditioning, floating point, cancellation | Stable vs unstable reformulations | C6 testing refresh | P4 gate attempt |
| 17 | P6: multivariable calculus and convexity bridge | Gradients, simple extrema, convex examples | D3 preview | P6 partial check |
| 18 | P7: ODE foundations | IVP meaning, systems, stability vocabulary | D10 preview | P7 partial check |
| 19 | P13: mathematical modeling basics | Variables, assumptions, units, validation, limiting cases | Referat scan | G7 partial check |
| 20 | Buffer and reassessment P1-P7/P13 | Mixed exercises, oral definitions, error log | No new official topic | Numerical-methods entry decision |

## Adaptive rules

- If P3 remains below 2/3 at week 9, weeks 10-12 become linear-algebra repair; analysis shifts later.
- If P5 remains below 2/3 at week 14, numerical differentiation/quadrature do not start.
- If P1/P2 remain below 2/3, discrete math and convergence theorem work stay in preview mode.
- If software maintenance consumes more than 15 percent of weekly time, reduce it until math gates recover.
- If a topic feels abstract, add a geometric or computational representation before adding formalism.
- If P4 remains below 2/3 at week 16, numerical linear algebra, finite differences, and stability-heavy topics remain locked.

## Start recommendation after redesign

First learning topic after this redesign should be:

`01_Mathematical_Foundations/Sets_Relations_Functions_Logic`

Instructional framing:

`Mathematical objects, functions, graphs, and notation as preparation for vectors, matrices, and numerical methods.`

First Learning Unit:

`SRFL-01 Mathematical objects, notation, examples, and counterexamples`

Do not start official numerical-methods topics until the minimum mathematical base is passed.
