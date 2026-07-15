# Topic inventory

Initialization date: 2026-07-15.
Official syllabus integrated: 2026-07-15.

Status vocabulary is defined in `PROGRESS.md`. Every topic below starts as `Not started`.

## Folder map

| Domain | Folder | Purpose |
|---|---|---|
| Mathematical foundations | `01_Mathematical_Foundations/` | Repair the prerequisite mathematics needed by the official syllabus. |
| Numerical methods | `02_Numerical_Methods/` | Cover all numerical-methods exam items, including approximation, ODE/PDE schemes, variational methods, and nonlinear equations. |
| Discrete mathematics and modeling | `03_Discrete_Optimization/` | Cover set/logic algebra, graph theory, optimization, optimal control, dynamic programming, minimax, and learning/game/Markov models. |
| Computer science foundations | `04_Computer_Science/` | Cover operating systems, languages, compilers, OOP, parallel programming, automata, software engineering, databases, and related conceptual systems. |
| Computational practice | `05_Computational_Practice/` | Support numerical implementation, testing, and experiments when they strengthen exam readiness. |
| Exam preparation | `06_Exam_Preparation/` | Diagnostics, mock exams, oral rehearsals, referat planning, remediation, and readiness reports. |
| Sources | `07_Sources/` | Official syllabus text, bibliography, source annotations, and future past-exam materials. |
| Sessions | `08_Sessions/` | Dated study logs created from `09_Templates/SESSION_TEMPLATE.md`. |

## Prerequisite repair inventory

These topics are not separate official exam questions, but they are needed because the learner currently remembers little mathematics.

| Driver | Topic | Future document | Key prerequisites |
|---|---|---|---|
| Whole syllabus | Proof methods and mathematical language | `01_Mathematical_Foundations/Proof_Methods/OVERVIEW.md` | None |
| II.1, II.2, III.4 | Sets, relations, functions, and logic | `01_Mathematical_Foundations/Sets_Relations_Functions_Logic/OVERVIEW.md` | Proof methods |
| I.1, I.4, II.3, II.6 | Linear algebra foundations | `01_Mathematical_Foundations/Linear_Algebra/OVERVIEW.md` | Systems of equations, vectors |
| I.4, I.6-I.9 | Norms, inner products, conditioning | `01_Mathematical_Foundations/Norms_Conditioning/OVERVIEW.md` | Linear algebra, analysis |
| I.1-I.3, I.5, I.10 | Single-variable analysis and Taylor formula | `01_Mathematical_Foundations/Analysis_Taylor/OVERVIEW.md` | Proof methods |
| I.10, II.3, II.6, II.9 | Multivariable calculus and convexity bridge | `01_Mathematical_Foundations/Multivariable_Calculus_Convexity/OVERVIEW.md` | Analysis, linear algebra |
| I.5, I.6, II.7 | ODE foundations | `01_Mathematical_Foundations/ODE_Foundations/OVERVIEW.md` | Analysis, linear algebra |
| I.7-I.9 | PDE and mathematical-physics basics | `01_Mathematical_Foundations/PDE_Math_Physics_Basics/OVERVIEW.md` | ODE, multivariable calculus |
| I.1, I.9 | Hilbert-space and variational basics | `01_Mathematical_Foundations/Hilbert_Variational_Basics/OVERVIEW.md` | Linear algebra, analysis |
| II.11 | Probability and Markov basics | `01_Mathematical_Foundations/Probability_Markov_Basics/OVERVIEW.md` | Sets, counting |
| III block | Programming and computer architecture basics | `04_Computer_Science/Programming_Architecture_Basics/OVERVIEW.md` | None |

## Official syllabus topic inventory

| Syllabus item | Domain | Topic | Future document | Key prerequisites |
|---|---|---|---|---|
| I.1 | Numerical methods | Interpolation and approximation | `02_Numerical_Methods/Interpolation_Approximation/OVERVIEW.md` | Analysis, linear algebra, Hilbert-space basics |
| I.2 | Numerical methods | Numerical differentiation | `02_Numerical_Methods/Numerical_Differentiation/OVERVIEW.md` | Taylor formula, floating point |
| I.3 | Numerical methods | Numerical quadrature | `02_Numerical_Methods/Numerical_Quadrature/OVERVIEW.md` | Taylor formula, interpolation |
| I.4 | Numerical methods | Iterative numerical linear algebra | `02_Numerical_Methods/Iterative_Linear_Algebra/OVERVIEW.md` | Linear algebra, norms, conditioning |
| I.5 | Numerical methods | Numerical ODE IVP methods | `02_Numerical_Methods/ODE_IVP_Methods/OVERVIEW.md` | ODE foundations, stability, Taylor formula |
| I.6 | Numerical methods | Difference schemes for ODE BVP | `02_Numerical_Methods/Difference_Schemes_ODE_BVP/OVERVIEW.md` | ODE BVP, norms, linear algebra |
| I.7 | Numerical methods | Elliptic PDE difference schemes | `02_Numerical_Methods/Elliptic_PDE_Difference_Schemes/OVERVIEW.md` | PDE basics, difference schemes |
| I.8 | Numerical methods | Parabolic PDE difference schemes | `02_Numerical_Methods/Parabolic_PDE_Difference_Schemes/OVERVIEW.md` | PDE basics, stability |
| I.9 | Numerical methods | Variational and FEM methods | `02_Numerical_Methods/Variational_FEM_Methods/OVERVIEW.md` | Hilbert and variational basics |
| I.10 | Numerical methods | Nonlinear equations | `02_Numerical_Methods/Nonlinear_Equations/OVERVIEW.md` | Calculus, linear algebra |
| II.1 | Discrete/modeling | Set algebra and cardinality | `03_Discrete_Optimization/Set_Algebra_Cardinality/OVERVIEW.md` | Sets, proof methods |
| II.2 | Discrete/modeling | Boolean algebra and Post theorem | `03_Discrete_Optimization/Boolean_Algebra_Post/OVERVIEW.md` | Logic, proof methods |
| II.3 | Discrete/modeling | Linear programming and simplex | `03_Discrete_Optimization/Linear_Programming_Simplex/OVERVIEW.md` | Linear algebra, convexity |
| II.4 | Discrete/modeling | Combinatorial optimization problems | `03_Discrete_Optimization/Combinatorial_Optimization_Problems/OVERVIEW.md` | Algorithms, graphs |
| II.5 | Discrete/modeling | Graph theory and graph optimization | `03_Discrete_Optimization/Graph_Theory_Optimization/OVERVIEW.md` | Discrete proofs |
| II.6 | Discrete/modeling | Convex nonsmooth KKT | `03_Discrete_Optimization/Convex_Nonsmooth_KKT/OVERVIEW.md` | Convex analysis, subgradients |
| II.7 | Discrete/modeling | Optimal control and Pontryagin principle | `03_Discrete_Optimization/Optimal_Control_Pontryagin/OVERVIEW.md` | ODE, optimization |
| II.8 | Discrete/modeling | Minimax and optimal search algorithms | `03_Discrete_Optimization/Minimax_Optimal_Search/OVERVIEW.md` | Optimization, algorithms |
| II.9 | Discrete/modeling | Penalty methods | `03_Discrete_Optimization/Penalty_Methods/OVERVIEW.md` | KKT, constrained optimization |
| II.10 | Discrete/modeling | Dynamic programming | `03_Discrete_Optimization/Dynamic_Programming/OVERVIEW.md` | Recurrences, optimization |
| II.11 | Discrete/modeling | Learning, game, automata, and Markov models | `03_Discrete_Optimization/Learning_Game_Markov_Models/OVERVIEW.md` | Linear algebra, probability, automata |
| III.1 | Computer science | Operating systems foundations | `04_Computer_Science/Operating_Systems_Foundations/OVERVIEW.md` | Programming and architecture basics |
| III.2 | Computer science | Programming languages, compilers, interpreters | `04_Computer_Science/Programming_Languages_Compilers_Interpreters/OVERVIEW.md` | Programming basics |
| III.3 | Computer science | OOP and parallel programming foundations | `04_Computer_Science/OOP_Parallel_Programming/OVERVIEW.md` | Programming basics |
| III.4 | Computer science | Formal languages and finite automata | `04_Computer_Science/Formal_Languages_Automata/OVERVIEW.md` | Sets, logic, induction |
| III.5 | Computer science | Translation, linking, loading, interlanguage interfaces | `04_Computer_Science/Translation_Linking_Loading/OVERVIEW.md` | Compilers, systems basics |
| III.6 | Computer science | Software engineering, testing, verification | `04_Computer_Science/Software_Engineering_Testing_Verification/OVERVIEW.md` | Programming practice |
| III.7 | Computer science | Object-oriented programming model | `04_Computer_Science/Object_Oriented_Model/OVERVIEW.md` | Programming basics |
| III.8 | Computer science | Expert systems and knowledge representation | `04_Computer_Science/Expert_Systems_Knowledge_Representation/OVERVIEW.md` | Logic, data structures |
| III.9 | Computer science | Multimedia, hypermedia, intelligent tutoring systems | `04_Computer_Science/Multimedia_Hypermedia_ITS/OVERVIEW.md` | Software systems basics |
| III.10 | Computer science | Database systems foundations | `04_Computer_Science/Database_Systems_Foundations/OVERVIEW.md` | Data structures, systems basics |
| Referat | Exam preparation | Special-discipline referat | `06_Exam_Preparation/Referat_Plan/OVERVIEW.md` | Source work, research question |

## Inventory maintenance rules

- The official syllabus item identifier must stay visible in every topic file.
- Create detailed topic files from `09_Templates/TOPIC_TEMPLATE.md` only when the topic enters `Reconnaissance`.
- Use `source_researcher` before changing official-source or bibliography claims.
- Use `mathematical_critic` before compressing, merging, or skipping mathematical topics.
- Do not mark a topic complete without evidence from `COMPLETION_RUBRICS.md`.

## Design attributes

Difficulty scale: 1 = light conceptual survey, 2 = standard undergraduate recall, 3 = serious repair, 4 = mathematically demanding, 5 = advanced or high-risk.

| ID | Syllabus item | Topic | Difficulty | Priority | Recommended placement |
|---|---|---|---|---|---|
| P1 | Prerequisite | Proof methods and mathematical language | 3 | Critical | Weeks 1-2 |
| P2 | Prerequisite | Sets, relations, functions, and logic | 2 | Critical | Weeks 2-4 |
| P3 | Prerequisite | Linear algebra foundations | 3 | Critical | Weeks 3-5 |
| P4 | Prerequisite | Norms, inner products, and conditioning | 4 | Critical | Weeks 5, 21-22 |
| P5 | Prerequisite | Single-variable analysis and Taylor formula | 3 | Critical | Weeks 6-8 |
| P6 | Prerequisite | Multivariable calculus and convexity bridge | 4 | High | Week 10 |
| P7 | Prerequisite | ODE foundations | 4 | Critical | Week 9 |
| P8 | Prerequisite | PDE and mathematical-physics basics | 5 | High | Week 13 |
| P9 | Prerequisite | Hilbert-space and variational basics | 5 | High | Week 11 |
| P10 | Prerequisite | Probability and Markov basics | 3 | Medium | Week 41 remediation lane |
| P11 | Prerequisite | Programming and computer architecture basics | 2 | Critical | Weeks 2-4 |
| P12 | Prerequisite | Algorithms and data structures basics | 3 | High | Weeks 9-12 |
| P13 | Prerequisite | Mathematical modeling basics | 3 | Critical | Weeks 11-13 |
| N1 | I.1 | Interpolation and approximation | 4 | Critical | Weeks 14-15 |
| N2 | I.2 | Numerical differentiation | 3 | Critical | Week 17 |
| N3 | I.3 | Numerical quadrature | 4 | Critical | Week 18 |
| N4 | I.4 | Iterative numerical linear algebra | 5 | Critical | Weeks 21-22 |
| N5 | I.5 | Numerical ODE IVP methods | 5 | Critical | Weeks 25-26 |
| N6 | I.6 | Difference schemes for ODE BVP | 5 | Critical | Week 27 |
| N7 | I.7 | Elliptic PDE difference schemes | 5 | High | Week 28 |
| N8 | I.8 | Parabolic PDE difference schemes | 5 | High | Week 29 |
| N9 | I.9 | Variational and FEM methods | 5 | High | Week 31 |
| N10 | I.10 | Nonlinear equations | 4 | Critical | Week 19 |
| D1 | II.1 | Set algebra and cardinality | 3 | Critical | Weeks 3-4, 17 |
| D2 | II.2 | Boolean algebra and Post theorem | 4 | High | Weeks 5-7, 19 |
| D3 | II.3 | Linear programming and simplex | 4 | Critical | Week 23 |
| D4 | II.4 | Combinatorial optimization problems | 4 | High | Week 32 |
| D5 | II.5 | Graph theory and graph optimization | 5 | Critical | Weeks 9-10, 21, 28, 33 |
| D6 | II.6 | Convex nonsmooth KKT | 5 | High | Week 35 |
| D7 | II.7 | Optimal control and Pontryagin principle | 5 | High | Week 36 |
| D8 | II.8 | Minimax and optimal search algorithms | 4 | Medium | Week 37 |
| D9 | II.9 | Penalty methods | 4 | High | Week 38 |
| D10 | II.10 | Dynamic programming | 4 | High | Weeks 25, 40 |
| D11 | II.11 | Learning, game, automata, and Markov models | 5 | Medium | Week 41 |
| C1 | III.1 | Operating systems foundations | 3 | Critical | Weeks 3, 18 |
| C2 | III.2 | Programming languages, compilers, interpreters | 3 | Critical | Weeks 4, 23 |
| C3 | III.3 | OOP and parallel programming foundations | 3 | High | Weeks 5, 26 |
| C4 | III.4 | Formal languages and finite automata | 4 | Critical | Weeks 7, 9, 14 |
| C5 | III.5 | Translation, linking, loading, interlanguage interfaces | 4 | High | Weeks 11, 27 |
| C6 | III.6 | Software engineering, testing, verification | 3 | Critical | Weeks 6, 22, 38 |
| C7 | III.7 | Object-oriented programming model | 2 | High | Week 32 |
| C8 | III.8 | Expert systems and knowledge representation | 3 | Medium | Week 33 |
| C9 | III.9 | Multimedia, hypermedia, intelligent tutoring systems | 2 | Medium | Week 37 |
| C10 | III.10 | Database systems foundations | 3 | High | Weeks 10, 29 |
| R1 | Referat | Special-discipline referat | 4 | Critical | Weeks 16, 31, 44-45, 50 |
