# Educational system design

Design date: 2026-07-15.

Scope: project design only. No teaching, diagnostics, or topic notes.

Primary source: `07_Sources/OFFICIAL_SYLLABUS.md`.

## Design assumptions

- The learner remembers little mathematics.
- The preparation horizon is one year.
- The official syllabus has three exam blocks plus a referat requirement.
- The plan must protect against late discovery of gaps in discrete mathematics, modeling, and computer software.
- C# may be used for practice, but it is not an official syllabus requirement.

## Exam structure

| Block | Official scope | Design consequence |
|---|---|---|
| I | Numerical methods | Requires analysis, linear algebra, ODE, PDE, Hilbert-space and variational basics, error/stability/convergence language. |
| II | Discrete mathematics and mathematical modeling | Requires proof methods, set and logic algebra, graph theory, optimization, optimal control, dynamic programming, minimax, Markov/game/modeling vocabulary. |
| III | Mathematical software for computers | Requires conceptual CS breadth: OS, compilers/interpreters, OOP, parallel programming, formal languages, linking/loading, software engineering, expert systems, hypermedia, DBMS. |
| Referat | Research-potential essay | Requires source work, problem formulation, literature review, expected results, and a constrained writing plan. |

## Topic decomposition

### Prerequisite repair topics

| ID | Topic | Required for | Difficulty | Priority |
|---|---|---|---|---|
| P1 | Proof methods and mathematical language | Most mathematical topics | 3 | Critical |
| P2 | Sets, relations, functions, and logic | II.1, II.2, III.4 | 2 | Critical |
| P3 | Linear algebra foundations | I.1, I.4, II.3, II.6 | 3 | Critical |
| P4 | Norms, inner products, and conditioning | I.1, I.4, I.6-I.9 | 4 | Critical |
| P5 | Single-variable analysis and Taylor formula | I.2, I.3, I.5, I.10 | 3 | Critical |
| P6 | Multivariable calculus and convexity bridge | I.10, II.3, II.6, II.9 | 4 | High |
| P7 | ODE foundations | I.5, I.6, II.7 | 4 | Critical |
| P8 | PDE and mathematical-physics basics | I.7, I.8, I.9 | 5 | High |
| P9 | Hilbert-space and variational basics | I.1, I.9 | 5 | High |
| P10 | Probability and Markov basics | II.11 | 3 | Medium |
| P11 | Programming and computer architecture basics | III block | 2 | Critical |
| P12 | Algorithms and data structures basics | II.4, II.5, II.8, II.10, III.8, III.10 | 3 | High |
| P13 | Mathematical modeling basics | II block, referat | 3 | Critical |

Difficulty scale: 1 = light conceptual survey, 2 = standard undergraduate recall, 3 = serious repair, 4 = mathematically demanding, 5 = advanced or high-risk.

### Official topics

| ID | Syllabus | Topic | Folder/file | Difficulty | Primary dependencies | Recommended phase |
|---|---|---|---|---|---|---|
| N1 | I.1 | Interpolation and approximation | `02_Numerical_Methods/Interpolation_Approximation/OVERVIEW.md` | 4 | P3, P4, P5, P9 | Weeks 14-15 |
| N2 | I.2 | Numerical differentiation | `02_Numerical_Methods/Numerical_Differentiation/OVERVIEW.md` | 3 | P5, floating-point basics | Week 17 |
| N3 | I.3 | Numerical quadrature | `02_Numerical_Methods/Numerical_Quadrature/OVERVIEW.md` | 4 | P5, N1 | Week 18 |
| N4 | I.4 | Iterative numerical linear algebra | `02_Numerical_Methods/Iterative_Linear_Algebra/OVERVIEW.md` | 5 | P3, P4 | Weeks 21-22 |
| N5 | I.5 | Numerical ODE IVP methods | `02_Numerical_Methods/ODE_IVP_Methods/OVERVIEW.md` | 5 | P5, P7 | Weeks 25-26 |
| N6 | I.6 | Difference schemes for ODE BVP | `02_Numerical_Methods/Difference_Schemes_ODE_BVP/OVERVIEW.md` | 5 | P4, P7, N5 | Week 27 |
| N7 | I.7 | Elliptic PDE difference schemes | `02_Numerical_Methods/Elliptic_PDE_Difference_Schemes/OVERVIEW.md` | 5 | P8, N6 | Week 28 |
| N8 | I.8 | Parabolic PDE difference schemes | `02_Numerical_Methods/Parabolic_PDE_Difference_Schemes/OVERVIEW.md` | 5 | P8, N5, N6 | Week 29 |
| N9 | I.9 | Variational and FEM methods | `02_Numerical_Methods/Variational_FEM_Methods/OVERVIEW.md` | 5 | P4, P8, P9, N1 | Week 31 |
| N10 | I.10 | Nonlinear equations | `02_Numerical_Methods/Nonlinear_Equations/OVERVIEW.md` | 4 | P3, P5, P6 | Week 19 |
| D1 | II.1 | Set algebra and cardinality | `03_Discrete_Optimization/Set_Algebra_Cardinality/OVERVIEW.md` | 3 | P1, P2 | Weeks 3-4, 17 |
| D2 | II.2 | Boolean algebra and Post theorem | `03_Discrete_Optimization/Boolean_Algebra_Post/OVERVIEW.md` | 4 | P1, P2 | Weeks 5-7, 19 |
| D3 | II.3 | Linear programming and simplex | `03_Discrete_Optimization/Linear_Programming_Simplex/OVERVIEW.md` | 4 | P3, P6, P13 | Week 23 |
| D4 | II.4 | Combinatorial optimization problems | `03_Discrete_Optimization/Combinatorial_Optimization_Problems/OVERVIEW.md` | 4 | P12, D5, P13 | Week 32 |
| D5 | II.5 | Graph theory and graph optimization | `03_Discrete_Optimization/Graph_Theory_Optimization/OVERVIEW.md` | 5 | P1, P2, P12 | Weeks 9-10, 21, 28, 33 |
| D6 | II.6 | Convex nonsmooth KKT | `03_Discrete_Optimization/Convex_Nonsmooth_KKT/OVERVIEW.md` | 5 | P6, D3 | Week 35 |
| D7 | II.7 | Optimal control and Pontryagin principle | `03_Discrete_Optimization/Optimal_Control_Pontryagin/OVERVIEW.md` | 5 | P7, P13, D6 | Week 36 |
| D8 | II.8 | Minimax and optimal search algorithms | `03_Discrete_Optimization/Minimax_Optimal_Search/OVERVIEW.md` | 4 | P12, P13, D3 | Week 37 |
| D9 | II.9 | Penalty methods | `03_Discrete_Optimization/Penalty_Methods/OVERVIEW.md` | 4 | D3, D6, N10 | Week 38 |
| D10 | II.10 | Dynamic programming | `03_Discrete_Optimization/Dynamic_Programming/OVERVIEW.md` | 4 | P12, P13 | Weeks 25, 40 |
| D11 | II.11 | Learning, game, automata, and Markov models | `03_Discrete_Optimization/Learning_Game_Markov_Models/OVERVIEW.md` | 5 | P3, P10, P13, C4 | Week 41 |
| C1 | III.1 | Operating systems foundations | `04_Computer_Science/Operating_Systems_Foundations/OVERVIEW.md` | 3 | P11 | Weeks 3, 18 |
| C2 | III.2 | Programming languages, compilers, interpreters | `04_Computer_Science/Programming_Languages_Compilers_Interpreters/OVERVIEW.md` | 3 | P11, C4 | Weeks 4, 23 |
| C3 | III.3 | OOP and parallel programming foundations | `04_Computer_Science/OOP_Parallel_Programming/OVERVIEW.md` | 3 | P11 | Weeks 5, 26 |
| C4 | III.4 | Formal languages and finite automata | `04_Computer_Science/Formal_Languages_Automata/OVERVIEW.md` | 4 | P1, P2 | Weeks 7, 9, 14 |
| C5 | III.5 | Translation, linking, loading, interlanguage interfaces | `04_Computer_Science/Translation_Linking_Loading/OVERVIEW.md` | 4 | C1, C2 | Weeks 11, 27 |
| C6 | III.6 | Software engineering, testing, verification | `04_Computer_Science/Software_Engineering_Testing_Verification/OVERVIEW.md` | 3 | P11 | Weeks 6, 22, 38 |
| C7 | III.7 | Object-oriented programming model | `04_Computer_Science/Object_Oriented_Model/OVERVIEW.md` | 2 | P11, C3 | Week 32 |
| C8 | III.8 | Expert systems and knowledge representation | `04_Computer_Science/Expert_Systems_Knowledge_Representation/OVERVIEW.md` | 3 | P2, P12 | Week 33 |
| C9 | III.9 | Multimedia, hypermedia, intelligent tutoring systems | `04_Computer_Science/Multimedia_Hypermedia_ITS/OVERVIEW.md` | 2 | P11, C6 | Week 37 |
| C10 | III.10 | Database systems foundations | `04_Computer_Science/Database_Systems_Foundations/OVERVIEW.md` | 3 | P12, P11 | Weeks 10, 29 |
| R1 | Referat | Special-discipline referat | `06_Exam_Preparation/Referat_Plan/OVERVIEW.md` | 4 | P13, source work, selected research direction | Weeks 16, 31, 44-45, 50 |

## Optimal study order

1. Establish prerequisites P1-P13 with early exposure to all official blocks.
2. Study low-level discrete and software vocabulary in parallel with mathematical repair.
3. Enter numerical methods through approximation, differentiation, quadrature, nonlinear equations, and iterative linear algebra.
4. Move to ODE methods, then difference schemes, then PDE and variational methods.
5. Develop optimization/modeling topics from linear programming to graph/combinatorial optimization, KKT, optimal control, minimax, penalty methods, dynamic programming, and learning/game/Markov models.
6. Consolidate computer software as an oral-answer block rather than as a programming course.
7. Prepare referat after the learner has enough mathematical and source context to formulate a credible research problem.
8. Reserve the final quarter for mixed mocks, repair, oral rehearsal, and referat completion.

## Directory-structure assessment

The current top-level structure is sufficient for project design, but two refinements are recommended before topic files are created:

- Rename or supplement `03_Discrete_Optimization/` with a clearer modeling owner, such as `03_Discrete_Modeling_Optimization/`.
- Add an optional `10_Design/` or keep design files under `00_Roadmap/`; current design documents are placed under `00_Roadmap/` to avoid unnecessary folder churn.

Do not create all topic folders yet. Create a topic folder only when the topic enters `Reconnaissance`.

## Design stop condition

This design phase is complete when:

- each official syllabus item has a topic, folder/file target, difficulty, dependencies, and suggested phase;
- prerequisite repair topics are explicit;
- dependency graph and map exist;
- the one-year roadmap exists;
- unresolved source/exam-format questions are recorded;
- no teaching notes or diagnostics have been started.
