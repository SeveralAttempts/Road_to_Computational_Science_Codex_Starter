# 52-week roadmap

Initialization date: 2026-07-15.
Official syllabus integrated: 2026-07-15.
Personalized recovery revision: 2026-07-15.

This plan is personalized for a strong software engineer with weak retained mathematics:

- mathematical language, sets, and logic: 1.5 / 3;
- linear algebra: 0.5 / 3;
- functions and analysis: 1 / 3;
- algorithms/programming/software: 2.5 / 3;
- graph/discrete intuition: about 1.5-2 / 3.

The first 20 weeks are recovery-first. Full official numerical-methods topics are delayed until the safe mathematical base is present.

## Weekly rhythm during recovery

- 3 blocks: mathematical recovery.
- 2 blocks: practice/problem solving.
- 1 block: software/discrete maintenance.
- 1 block: review, oral recall, and error log.

Implementation work is allowed only as a check after manual reasoning is correct.

## Personalized mastery gates

| Gate | Required before | Evidence |
|---|---|---|
| G0 Mathematical orientation | Any formal study | Can distinguish object, notation, example, proof, counterexample. |
| G1 Functions and logic | Linear algebra, discrete math, analysis | Can use for all/exists, subset, function/domain/range, graph interpretation. |
| G2 Linear algebra foundation | Least squares, numerical linear algebra, simplex, KKT, PDE schemes | Score at least 2/3; systems, vectors, matrices, rank/nullspace, basis, linear maps, determinant zero, orthogonality, projections, eigenvectors. |
| G3 Analysis and Taylor | Numerical differentiation, quadrature, ODE methods | Score at least 2/3; limits, sequences, continuity, derivative/integral meaning, Taylor theorem with remainder, asymptotics. |
| G4 Numerical reliability language | Official numerical methods | Score at least 2/3; local/global error, truncation/roundoff, residual/forward error, conditioning/stability/convergence. |
| G5 ODE foundation | Runge-Kutta, multistep, stiffness, optimal control | Can explain IVP, system, equilibrium/stability at an entry level. |
| G6 PDE/variational foundation | Poisson, heat, FEM, Ritz, Galerkin | Can explain boundary condition, PDE example, weak/variational idea at a minimal level. |
| G7 Modeling foundation | Optimization/modeling/referat | Can state variables, assumptions, dimensions, validation plan, and model limitations. |

## Weeks 1-20: recovery-first mathematical base

| Week | Main focus | Practice | Maintenance lane | Output |
|---|---|---|---|---|
| 1 | SRFL-01 -> G0 check -> begin SRFL-02 only if G0 passes | Translate statements; tiny proofs; counterexamples | Software vocabulary refresh | G0 check |
| 2 | SRFL-03 to SRFL-06: sets, relations, functions, graphs | Function tables, graph reading, domain/range | Algorithmic notation | G1 partial check |
| 3 | P2/P3 bridge: coordinates, points, vectors | Vector arithmetic, distance, geometric pictures | Graph/tree vocabulary | G1 check |
| 4 | P3: systems of equations and elimination | 2x2 and 3x3 systems; geometric meaning | OS/compiler oral definitions | G2 partial check |
| 5 | P3: matrices and matrix-vector multiplication | Linear transformations, systems, manual checks | Big-O precision | G2 partial check |
| 6 | P3: span, basis, independence | Examples and counterexamples | Tree and graph vocabulary | G2 partial check |
| 7 | P3: rank, nullspace, determinant meaning | Unique/no/infinite solution cases | Formal languages vocabulary | G2 partial check |
| 8 | P3: orthogonality, projections, least-squares preview | Dot products, projections, residual geometry | OOP/DB oral definitions | G2 partial check |
| 9 | P3: eigenvalues/eigenvectors and linear maps | 2x2 examples and geometric meaning | Testing/verification vocabulary | G2 gate attempt |
| 10 | P5: functions, limits, sequences | Graphs, limiting behavior, sequences | Graph traversals | G3 partial check |
| 11 | P5: continuity and derivative meaning | Slopes, rates, local linearization | Software maintenance | G3 partial check |
| 12 | P5: integral meaning and accumulation | Areas, sums, accumulation | No new software topics | G3 partial check |
| 13 | P5: Taylor theorem with remainder | First/second-order approximations | C4 vocabulary | G3 partial check |
| 14 | P5: asymptotics and convergence | Sequences, series intuition, Big-O quantifiers | D5 graph vocabulary | G3 gate attempt |
| 15 | P4: norms, residuals, forward/backward error | Norms and residual vs solution error | C1/C2 oral refresh | G4 partial check |
| 16 | P4: conditioning, floating point, cancellation | Stable vs unstable reformulations | C6 testing refresh | G4 gate attempt |
| 17 | P6: multivariable calculus and convexity bridge | Gradients, simple extrema, convex examples | D3 preview | P6 partial check |
| 18 | P7: ODE foundations | IVP meaning, systems, stability vocabulary | D10 preview | G5 partial check |
| 19 | P13: mathematical modeling basics | Variables, assumptions, units, validation | Referat scan | G7 partial check |
| 20 | Buffer and reassessment P1-P7/P13 | Mixed exercises, oral definitions, error log | No new official topic | Safe-base decision |

## Weeks 21-34: core numerical methods after safe-base gate

| Week | Main focus | Secondary lane | Output |
|---|---|---|---|
| 21 | N10 nonlinear equations | D1 set algebra consolidation | Fixed-point/Newton readiness and failure cases |
| 22 | N2 numerical differentiation | C4 formal languages preview | Total-error language |
| 23 | N3 numerical quadrature | D2 Boolean algebra preview | Quadrature/error-order practice |
| 24 | Review and buffer | Repair failed gates | P1-P5/P4 stability check |
| 25 | N1 interpolation and polynomial approximation | C1 OS process states | Interpolation problem set |
| 26 | N1 least squares and splines | D3 linear programming preview | Least-squares bridge to linear algebra |
| 27 | N4 iterative linear algebra I | D5 graph basics | Convergence and conditioning checklist |
| 28 | N4 iterative linear algebra II | C6 testing/verification | Slow/fast method comparison |
| 29 | Review and buffer | Oral mini-mock N1-N4/N10 | Numerical readiness report |
| 30 | N5 Runge-Kutta order/error | D10 dynamic programming preview | ODE method derivation practice |
| 31 | N5 stiffness and multistep methods | C3 parallel programming | Stability and stiffness explanations |
| 32 | N6 difference schemes for ODE BVP | C5 linking/loading | Approximation-stability-convergence answer |
| 33 | Review and buffer | Written mini-mock I | Repair plan |
| 34 | P8 PDE basics and P9 variational basics | D5 graph theory | G6 partial check |

## Weeks 35-44: PDE schemes, variational methods, optimization, and modeling

| Week | Main focus | Secondary lane | Output |
|---|---|---|---|
| 35 | N7 Poisson Dirichlet difference schemes | C10 databases | Maximum-principle and convergence outline |
| 36 | N8 heat equation schemes | D5 planarity/coloring | Stability and separation-of-variables-for-schemes |
| 37 | N9 Galerkin, FEM, Ritz, integral-interpolation | Referat direction shortlist | Variational comparison |
| 38 | D3 linear programming and simplex | C7 OOP model | Optimization model formulation |
| 39 | D4 knapsack, TSP, assignment | C8 expert systems | Combinatorial model map |
| 40 | D5 graph optimization | C9 hypermedia/ITS | Graph problem set |
| 41 | D6 nonsmooth KKT | N10 nonlinear systems review | KKT hypotheses checklist |
| 42 | D7 Pontryagin maximum principle | ODE review | Simple optimal-control oral answer |
| 43 | D8 minimax and D9 penalty methods | KKT review | Minimax and penalty failure cases |
| 44 | Review and buffer | Full syllabus gap audit | Updated progress report |

## Weeks 45-52: remaining modeling, software consolidation, referat, and exam rehearsal

| Week | Main focus | Secondary lane | Output |
|---|---|---|---|
| 45 | D10 dynamic programming | Algorithms review | Bellman principle answer |
| 46 | P10 probability/Markov basics and D11 models | C4 automata review | Learning/game/Markov model map |
| 47 | Referat plan and literature review | Use `source_researcher` if sources change | Referat outline |
| 48 | Referat draft and research problem formulation | Modeling validation checklist | Draft review |
| 49 | Written mock exam II | Oral repair | Error taxonomy |
| 50 | Oral exam rehearsal I | Examiner-style adaptive questioning | Remediation list |
| 51 | Buffer and weak-topic repair | Referat final polishing | Final corrections |
| 52 | Final mock and maintenance plan | Exam logistics checklist | Readiness report |

## Revision triggers

- G2 or G3 fails after week 20.
- G4 fails after week 20.
- Any later gate fails twice.
- Software maintenance expands beyond 15 percent of weekly time.
- Two consecutive weeks miss planned evidence.
- A mock answer uses intuition without hypotheses for a theorem-based topic.
- The referat topic requires a new prerequisite area.
