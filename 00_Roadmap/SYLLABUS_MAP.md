# Syllabus map

Initialization date: 2026-07-15.
Official syllabus integrated: 2026-07-15.

Primary source: user-provided official entrance-exam program for postgraduate specialty "Математическое моделирование, численные методы и комплексы программ".

This file is the authoritative mapping from official exam items to repository topics. All topics remain `Not started` until diagnostic evidence and study logs justify a different status.

## I. Численные методы

| Syllabus item | Repository topic | Folder/file | Prerequisites | Assessment evidence | Status | Notes |
|---|---|---|---|---|---|---|
| I.1 Interpolation, approximation, least squares, splines, uniform and Hilbert-space best approximation | Interpolation and approximation | `02_Numerical_Methods/Interpolation_Approximation/OVERVIEW.md` | Analysis, linear algebra, Hilbert-space basics | Oral derivation, approximation problem set, least-squares implementation | Not started | High-priority core item. |
| I.2 Numerical differentiation, construction of formulas, total error | Numerical differentiation | `02_Numerical_Methods/Numerical_Differentiation/OVERVIEW.md` | Taylor formula, floating-point arithmetic | Error decomposition and formula derivation | Not started | Must distinguish truncation and roundoff error. |
| I.3 Numerical integration, interpolation quadrature, Newton-Cotes, composite formulas, error order, highest algebraic accuracy | Numerical quadrature | `02_Numerical_Methods/Numerical_Quadrature/OVERVIEW.md` | Taylor formula, interpolation | Quadrature derivations and error estimates | Not started | Separate Newton-Cotes from Gaussian-type ideas. |
| I.4 Iterative methods of linear algebra, convergence, conditioning, variational approach | Iterative numerical linear algebra | `02_Numerical_Methods/Iterative_Linear_Algebra/OVERVIEW.md` | Linear algebra, norms, conditioning | Convergence theorem explanations and experiments | Not started | Includes slow/fast methods and variational framing. |
| I.5 IVP methods for ODE systems, Runge-Kutta, order/error, stiff systems, multistep methods | Numerical ODE IVP methods | `02_Numerical_Methods/ODE_IVP_Methods/OVERVIEW.md` | ODE theory, Taylor formula, stability | Method comparison, stability analysis, stiff example | Not started | Large item; likely split during study. |
| I.6 Difference schemes: approximation, stability, convergence for second-order ODE BVP | Difference schemes for ODE BVP | `02_Numerical_Methods/Difference_Schemes_ODE_BVP/OVERVIEW.md` | ODE BVP theory, linear algebra, norms | Scheme analysis and Lax-style reasoning at exam level | Not started | Core language for later PDE schemes. |
| I.7 Multidimensional BVPs of mathematical physics, Poisson Dirichlet problem, maximum principle, convergence | Difference schemes for elliptic PDE | `02_Numerical_Methods/Elliptic_PDE_Difference_Schemes/OVERVIEW.md` | PDE basics, difference schemes, linear algebra | Maximum principle explanation and convergence proof outline | Not started | Requires explicit PDE prerequisite not in old roadmap. |
| I.8 Nonstationary mathematical-physics problems, heat equation Cauchy problem, separation of variables for schemes, stability | Difference schemes for parabolic PDE | `02_Numerical_Methods/Parabolic_PDE_Difference_Schemes/OVERVIEW.md` | PDE basics, ODE/PDE stability, Fourier/separation methods | Stability analysis and scheme comparison | Not started | High risk if PDE foundations are skipped. |
| I.9 Boundary-value methods: integral-interpolation, Bubnov-Galerkin, FEM, Ritz | Variational and FEM methods | `02_Numerical_Methods/Variational_FEM_Methods/OVERVIEW.md` | Hilbert spaces, weak formulations, approximation | Derive weak form and compare methods | Not started | Needs functional-analysis bridge. |
| I.10 Numerical methods for nonlinear equations and systems | Nonlinear equations | `02_Numerical_Methods/Nonlinear_Equations/OVERVIEW.md` | Calculus, linear algebra, fixed-point theory basics | Newton/fixed-point derivations and failure cases | Not started | Should be studied before nonlinear optimization details. |

## II. Дискретная математика и математическое моделирование

| Syllabus item | Repository topic | Folder/file | Prerequisites | Assessment evidence | Status | Notes |
|---|---|---|---|---|---|---|
| II.1 Algebra of sets, finite/infinite sets, Cantor-Bernstein theorem, equations in set algebra | Set algebra and cardinality | `03_Discrete_Optimization/Set_Algebra_Cardinality/OVERVIEW.md` | Proof methods, logic | Proofs and set-equation exercises | Not started | Foundational for discrete block. |
| II.2 Logic algebra, Zhegalkin algebra, perfect normal forms, Post functional completeness theorem | Boolean algebra and functional completeness | `03_Discrete_Optimization/Boolean_Algebra_Post/OVERVIEW.md` | Logic, proof methods | Normal forms and completeness explanations | Not started | Specialized item; do not replace with generic logic only. |
| II.3 Linear optimization models, simplex method | Linear programming and simplex | `03_Discrete_Optimization/Linear_Programming_Simplex/OVERVIEW.md` | Linear algebra, convex geometry | Simplex problem solving and dual/geometric explanation if required | Not started | Core optimization item. |
| II.4 Brute-force extremal problems: knapsack, TSP, assignment | Combinatorial optimization problems | `03_Discrete_Optimization/Combinatorial_Optimization_Problems/OVERVIEW.md` | Algorithms, graph theory, complexity | Model formulation and algorithm comparison | Not started | Include exact, heuristic, and complexity awareness. |
| II.5 Graphs: Eulerian, Hamiltonian, trees, tree coding, planarity, coloring, graph optimization | Graph theory and graph optimization | `03_Discrete_Optimization/Graph_Theory_Optimization/OVERVIEW.md` | Sets, relations, discrete proofs | Graph proofs and problem set | Not started | Very large; likely split into subfiles. |
| II.6 Kuhn-Tucker theorem for convex nonsmooth mathematical programming | Convex nonsmooth KKT | `03_Discrete_Optimization/Convex_Nonsmooth_KKT/OVERVIEW.md` | Convex analysis, subgradients, optimization | Theorem statement with hypotheses and examples | Not started | Requires more than smooth calculus. |
| II.7 Pontryagin maximum principle for optimal control | Optimal control and Pontryagin principle | `03_Discrete_Optimization/Optimal_Control_Pontryagin/OVERVIEW.md` | ODE, variational thinking, optimization | State principle and solve simple canonical example | Not started | Advanced; schedule after ODE and optimization base. |
| II.8 Best guaranteed result, minimax problems, optimal algorithms for extremum search | Minimax and optimal search algorithms | `03_Discrete_Optimization/Minimax_Optimal_Search/OVERVIEW.md` | Optimization, algorithms | Minimax formulation and search-method comparison | Not started | Connects modeling and algorithms. |
| II.9 Penalty function method in optimization | Penalty methods | `03_Discrete_Optimization/Penalty_Methods/OVERVIEW.md` | Constrained optimization, KKT | Derivation, convergence intuition, failure cases | Not started | Tie to numerical optimization. |
| II.10 Dynamic programming, Bellman optimality principle as necessary and sufficient conditions | Dynamic programming | `03_Discrete_Optimization/Dynamic_Programming/OVERVIEW.md` | Recurrences, optimization, algorithms | Bellman principle and solved models | Not started | Important bridge to control and CS. |
| II.11 Learning, game, and behavior models; perceptron as dynamic system; automata and Markov game/behavior models | Learning, game, automata, and Markov models | `03_Discrete_Optimization/Learning_Game_Markov_Models/OVERVIEW.md` | Linear algebra, probability checkpoint, automata, dynamics | Conceptual oral answer and simple model analysis | Not started | Needs careful scope control. |

## III. Математическое обеспечение ЭВМ

| Syllabus item | Repository topic | Folder/file | Prerequisites | Assessment evidence | Status | Notes |
|---|---|---|---|---|---|---|
| III.1 OS kernel functions, jobs/processes, process states, interrupts | Operating systems foundations | `04_Computer_Science/Operating_Systems_Foundations/OVERVIEW.md` | Programming basics, computer architecture basics | Oral explanation and process-state model | Not started | Broad but exam likely conceptual. |
| III.2 High-level languages, compilers, interpreters | Programming languages, compilers, interpreters | `04_Computer_Science/Programming_Languages_Compilers_Interpreters/OVERVIEW.md` | Formal languages basics, programming | Compare compiler/interpreter pipeline | Not started | Connect to III.5. |
| III.3 Object-oriented programming, parallel programming | OOP and parallel programming foundations | `04_Computer_Science/OOP_Parallel_Programming/OVERVIEW.md` | Programming basics | Conceptual answers and small examples | Not started | Separate language-agnostic concepts from C# practice. |
| III.4 Formal languages and grammars, regular grammars, finite automata | Formal languages and finite automata | `04_Computer_Science/Formal_Languages_Automata/OVERVIEW.md` | Sets, relations, induction | Automata construction and grammar classification | Not started | Core theoretical CS item. |
| III.5 Programming languages and systems, object-code generation, linking, loading, interlanguage interfaces | Program translation, linking, loading | `04_Computer_Science/Translation_Linking_Loading/OVERVIEW.md` | Compilers, systems basics | Explain pipeline from source to executable | Not started | Needs systems vocabulary. |
| III.6 Software technology, design methods, debugging, testing, verification, CASE | Software engineering, testing, verification | `04_Computer_Science/Software_Engineering_Testing_Verification/OVERVIEW.md` | Programming practice | Testing/verification oral answer and examples | Not started | Also supports numerical code quality. |
| III.7 OOP technology: class, object, inheritance | Object-oriented programming model | `04_Computer_Science/Object_Oriented_Model/OVERVIEW.md` | Programming basics | Definitions and design examples | Not started | Overlaps III.3; owned here for class/object/inheritance. |
| III.8 Expert systems, knowledge representation, semantic networks, logical models | Expert systems and knowledge representation | `04_Computer_Science/Expert_Systems_Knowledge_Representation/OVERVIEW.md` | Logic, data structures | Compare representation models | Not started | Conceptual breadth item. |
| III.9 Multimedia, hypermedia, hypertext systems, intelligent tutoring system components | Multimedia, hypermedia, intelligent tutoring systems | `04_Computer_Science/Multimedia_Hypermedia_ITS/OVERVIEW.md` | Systems and software basics | Conceptual overview | Not started | Lower mathematical depth but explicit syllabus item. |
| III.10 DBMS, logical/physical organization, architecture, administrator, logical models, network and hierarchical models | Database systems foundations | `04_Computer_Science/Database_Systems_Foundations/OVERVIEW.md` | Data structures, systems basics | Model comparison and architecture explanation | Not started | Include relational model if needed as bridge, even though syllabus names network/hierarchical. |

## Referat requirement

| Requirement | Repository topic | Folder/file | Evidence | Status | Notes |
|---|---|---|---|---|---|
| Research-potential essay, max 10 pages, literature review, problem statement, relevance, fundamental/applied aspects, expected results, conclusion, bibliography, publications if any | Special-discipline referat | `06_Exam_Preparation/Referat_Plan/OVERVIEW.md` | Draft outline, literature review, final 10-page draft, review checklist | Not started | Must be planned separately from exam-topic learning. |

## Unmapped syllabus items

None from the provided syllabus text. Depth and exact expected rigor remain to be calibrated by past exam questions or official examples if available.

## Syllabus integration rules

- Use this file before choosing any topic.
- Do not delete a syllabus item because it seems old-fashioned or less useful.
- If a topic is split, preserve the original syllabus item in this file and link subtopics from `TOPIC_INVENTORY.md`.
- For every `Exam-ready` claim, require evidence matching `COMPLETION_RUBRICS.md`.
