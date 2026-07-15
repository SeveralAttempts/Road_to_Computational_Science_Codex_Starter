# Literature map

Research date: 2026-07-15.

Scope: literature map only. No teaching notes, diagnostics, or topic explanations.

Primary syllabus source: `07_Sources/OFFICIAL_SYLLABUS.md`.

## Evaluation scale

- Quality: A = primary/core source, B = strong supporting source, C = useful supplement.
- Level: 1 = introductory undergraduate, 2 = upper undergraduate, 3 = graduate entry, 4 = advanced graduate/reference.
- Status:
  - Verified online: source page or course page checked during research.
  - Provided bibliography: source supplied by the university list.
  - Bibliographic candidate: well-known source to verify before formal citation.

## Core source registry

### Numerical methods and mathematical modeling

| Code | Source | Type | Quality | Level | Status | Best for | Strengths |
|---|---|---|---|---|---|---|
| NM-U1 | MIT OCW 18.330, Introduction to Numerical Analysis | University course | A | 2-3 | Verified online | I.1-I.5, I.10 | Open lecture notes, assignments, broad match to root finding, interpolation, integration, ODEs, and numerical linear algebra. |
| NM-U2 | MIT OCW 16.920J, Numerical Methods for PDEs | University course | A | 3-4 | Verified online | I.6-I.9 | Graduate course with finite difference, finite volume, finite element, boundary element, direct and iterative solvers. |
| NM-B1 | Trefethen and Bau, Numerical Linear Algebra, 25th Anniversary Edition, SIAM, 2022 | Modern book | A | 3 | Verified online | I.1, I.4 | Clear treatment of least squares, conditioning, stability, systems, eigenvalues, and iterative methods. |
| NM-B2 | Trefethen, Approximation Theory and Approximation Practice, SIAM, extended ed. | Modern book | A | 3 | Verified online | I.1, I.3 | Strong for Chebyshev approximation, interpolation, practical approximation, annotated bibliography. |
| NM-B3 | LeVeque, Finite Difference Methods for Ordinary and Partial Differential Equations, SIAM, 2007 | Modern book | A | 3-4 | Verified online | I.5-I.8 | Directly matches ODE/PDE finite-difference schemes, BVPs, stability, stiff ODEs, diffusion equations. |
| NM-B4 | Hairer, Norsett, Wanner, Solving Ordinary Differential Equations I, Springer, 2nd ed. | Modern/reference book | A | 4 | Verified online | I.5 | Standard advanced reference for Runge-Kutta, extrapolation, multistep methods. |
| NM-B5 | Samarskii and Gulin, Numerical Methods, 1989 | Classic book | A | 3 | Provided bibliography | I.1-I.10 | Russian/Soviet exam-aligned classic, likely close to expected terminology. |
| NM-B6 | Bakhvalov, Zhidkov, Kobelkov, Numerical Methods, 1987 | Classic book | A | 3 | Provided bibliography | I.1-I.10 | Broad classic source for Russian numerical-methods programs. |
| NM-B7 | Berezin and Zhidkov, Methods of Computation, Vol. 1, 1966 | Classic book | B | 3 | Provided bibliography | I.1-I.4 | Strong classical computational-method foundations. |
| NM-B8 | Collatz, Functional Analysis and Numerical Mathematics, 1969 | Classic book | B | 3-4 | Provided bibliography | I.1, I.9 | Useful bridge between functional analysis, approximation, and numerical mathematics. |
| NM-B9 | Quarteroni, Sacco, Saleri, Numerical Mathematics | Modern book | A | 3 | Bibliographic candidate | I.1-I.10 | Balanced numerical-analysis text with theory and algorithms. |
| NM-B10 | Atkinson, An Introduction to Numerical Analysis | Classic/modern book | A | 3 | Bibliographic candidate | I.1-I.4, I.10 | Rigorous general numerical analysis. |
| NM-B11 | Higham, Accuracy and Stability of Numerical Algorithms | Modern/reference book | A | 4 | Bibliographic candidate | I.2, I.4, all error/stability work | Best reference for floating-point, conditioning, and stability. |
| NM-V1 | MIT OCW numerical-analysis videos where available | Video | B | 2-3 | Verified via OCW resource types | I.1-I.5, I.10 | Useful as review support, not replacement for problem solving. |
| NM-V2 | Trefethen ATAP video lectures | Video | B | 3 | Verified on ATAP page | I.1 | Good visual and computational support for approximation. |
| NM-A1 | Dahlquist, classic papers on stability and convergence of ODE methods | Article | A | 4 | Bibliographic candidate | I.5 | Foundational for multistep stability theory. |
| NM-A2 | Lax equivalence theorem sources | Article/theorem source | A | 4 | Bibliographic candidate | I.6-I.8 | Foundational for consistency-stability-convergence framing. |
| NM-A3 | Courant, Friedrichs, Lewy, 1928 CFL paper | Article | A | 4 | Bibliographic candidate | I.5, I.8 | Classic stability condition source. |
| NM-A4 | Courant, finite element origins and variational methods | Article | A | 4 | Bibliographic candidate | I.9 | Historical root of FEM/Ritz-Galerkin methods. |

### Discrete mathematics, optimization, control, modeling

| Code | Source | Type | Quality | Level | Status | Best for | Strengths |
|---|---|---|---|---|---|---|
| DM-U1 | MIT OCW 18.310, Principles of Discrete Applied Mathematics | University course | A | 2-3 | Verified online | II.1, II.4, II.5, II.10 | Applied discrete math and algorithms bridge. |
| DM-U2 | MIT OCW 6.006, Introduction to Algorithms | University course/video | A | 2 | Verified online | II.4, II.5, II.8, II.10 | Videos, notes, problem sets; strong for algorithms/data structures. |
| DM-B1 | Emelichev, Melnikov, Sarvanov, Tyshkevich, Lectures on Graph Theory, 1990 | Classic book | A | 2-3 | Provided bibliography | II.5 | Officially recommended graph-theory source. |
| DM-B1A | Diestel, Graph Theory, 6th ed., Springer, 2025 | Modern book | A | 3-4 | Candidate from subagent verified details | II.5 | Modern standard graph-theory text; strong for rigorous graph foundations. |
| DM-B2 | Knuth, The Art of Computer Programming, Vols. 1, 3, 4A/4B | Classic/reference book | A | 4 | Verified online | II.4, II.5, II.10, III algorithms background | Deep combinatorial and algorithmic reference. |
| DM-B3 | Cormen, Leiserson, Rivest, Stein, Introduction to Algorithms | Modern/classic book | A | 2-3 | Verified online | II.4, II.5, II.8, II.10 | Standard algorithmic reference for graph algorithms, DP, complexity, data structures. |
| DM-B4 | Rosen, Discrete Mathematics and Its Applications | Modern book | B | 1-2 | Bibliographic candidate | II.1, II.2, II.5 | Accessible bridge for weak discrete-math recall. |
| DM-B5 | Karmanov, Mathematical Programming, 2000 | Classic/official book | A | 3 | Provided bibliography | II.3, II.6, II.9 | Officially recommended optimization source. |
| DM-B6 | Boyd and Vandenberghe, Convex Optimization, Cambridge, 2004 | Modern book/course | A | 3-4 | Verified online | II.3, II.6, II.9 | Excellent for convexity, duality, KKT, algorithms; includes Stanford course materials. |
| DM-B7 | Bertsekas, Dynamic Programming and Optimal Control | Modern/reference book | A | 4 | Bibliographic candidate | II.10, II.11 | Deep source for Bellman principle, control, Markov models. |
| DM-B7A | Russell and Norvig, Artificial Intelligence: A Modern Approach, 4th US ed. | Modern book | A | 2-3 | Candidate from subagent verified details | II.11, III.8 | Broad modern source for game search, Markov/probabilistic reasoning, learning, and knowledge representation. |
| DM-B8 | Alekseev, Tikhomirov, Fomin, Optimal Control, 1979 | Classic/official book | A | 4 | Provided bibliography | II.7 | Officially recommended source for Pontryagin principle. |
| DM-B9 | Vasilev, Numerical Methods for Extremal Problems, 1982 | Classic/official book | A | 3-4 | Provided bibliography | II.8, II.9 | Officially recommended for extremal search and penalty methods. |
| DM-B10 | Moiseev, Elements of Theory of Optimal Systems, 1975 | Classic/official book | B | 3-4 | Provided bibliography | II.7, II.8, II.11 | Modeling/control orientation. |
| DM-B11 | Neimark, Kogan, Saveliev, Dynamic Models of Control Theory, 1985 | Classic/official book | B | 3-4 | Provided bibliography | II.11 | Dynamic models, behavior/game/control framing. |
| DM-B12 | Neimark, Dynamical Systems and Controlled Processes, 1978 | Classic/official book | B | 3-4 | Provided bibliography | II.7, II.11 | Dynamic systems and controlled-process background. |
| DM-U3 | Stanford EE364A / Boyd Convex Optimization materials | University course | A | 3-4 | Verified via Boyd page | II.3, II.6, II.9 | High-quality slides, examples, exercises. |
| DM-V1 | MIT 6.006 lecture videos | Video | A | 2 | Verified online | II.4, II.5, II.10 | Excellent algorithmic support. |
| DM-V2 | Stanford/Boyd convex optimization lectures | Video/course | A | 3-4 | Verified via Boyd page | II.3, II.6, II.9 | Strong KKT/duality optimization support. |
| DM-A1 | Dantzig simplex-method papers | Article | A | 4 | Bibliographic candidate | II.3 | Historical origin of simplex method. |
| DM-A2 | Kuhn and Tucker, nonlinear programming paper | Article | A | 4 | Bibliographic candidate | II.6 | Foundational KKT source. |
| DM-A3 | Bellman, dynamic programming papers/book foundations | Article/classic | A | 4 | Bibliographic candidate | II.10 | Foundational Bellman principle source. |
| DM-A4 | Pontryagin maximum principle original sources | Article/classic | A | 4 | Bibliographic candidate | II.7 | Foundational optimal-control source. |
| DM-A5 | Boscain, Sigalotti, Sugny, tutorial introduction to PMP for quantum optimal control | Article/tutorial | B | 3-4 | Verified online | II.7 | Modern tutorial for PMP intuition after classical study. |

### Computer software and systems

| Code | Source | Type | Quality | Level | Status | Best for | Strengths |
|---|---|---|---|---|---|---|
| CS-U1 | MIT OCW 6.828, Operating System Engineering | University course | A | 3 | Verified online | III.1, III.5 | Graduate OS course with notes, labs, exams, projects; strong for processes, interrupts, kernels, loading context. |
| CS-U2 | MIT OCW 6.005, Software Construction | University course | A | 2 | Verified online | III.6, III.7 | Software design, testing, correctness habits. |
| CS-U3 | Stanford CS143, Compilers | University course | A | 3 | Verified online | III.2, III.5 | Lectures and assignments covering lexing, parsing, semantic analysis, code generation, runtime environments. |
| CS-U4 | MIT OCW 18.404J, Theory of Computation | University course/video | A | 2-3 | Verified online | III.4 | Video lectures, notes, assignments; regular/context-free languages and computation theory. |
| CS-U5 | MIT OCW 6.045J, Automata, Computability, and Complexity | University course | A | 2-3 | Verified online | III.4 | Automata and computation theory from a CS perspective. |
| CS-U6 | MIT OCW 6.830, Database Systems | University course | A | 3 | Verified online | III.10 | Readings, notes, exams; relational model, internals, optimization, transactions. |
| CS-B1 | Olifer and Olifer, Network Operating Systems, 2003 | Official book | B | 2 | Provided bibliography | III.1 | Officially recommended Russian-language OS/network OS source. |
| CS-B2 | Shauцukova, Informatics Theory, chapters 6-7, 2000 | Official book | B | 1-2 | Provided bibliography | III.4, maybe III.8 | Officially recommended introductory CS theory support. |
| CS-B3 | Booch, Object-Oriented Analysis and Design with Applications, 2nd ed. | Classic book | A | 2-3 | Provided bibliography | III.3, III.7 | Classic OOP/OOD conceptual reference. |
| CS-B4 | Antonov, Parallel Programming with OpenMP, 2009 | Official book | B | 2-3 | Provided bibliography | III.3 | Officially recommended parallel-programming source. |
| CS-B5 | Mastikhina, Formal Languages and Automata, 2011 | Official book | B | 2 | Provided bibliography | III.4 | Direct syllabus match and likely concise exam preparation. |
| CS-B6 | Odintsov, Professional Programming: A Systems Approach, 2004 | Official book | B | 2-3 | Provided bibliography | III.2, III.5, III.6 | Officially recommended software-systems support. |
| CS-B7 | Mari State Technical University Multimedia Systems Lab, Hypermedia Software lectures | Official web source | B | 2 | Provided bibliography | III.9 | Directly aligned with hypermedia item. |
| CS-B8 | Kuznetsov, Fundamentals of Databases, 2nd ed., 2007 | Official book | A | 2-3 | Provided bibliography | III.10 | Officially recommended DBMS source. |
| CS-B9 | Tanenbaum and Bos, Modern Operating Systems | Modern book | A | 2-3 | Bibliographic candidate | III.1 | Clear modern OS textbook. |
| CS-B9A | Arpaci-Dusseau and Arpaci-Dusseau, Operating Systems: Three Easy Pieces | Modern book | A | 2-3 | Candidate from subagent verified details | III.1 | Free, teachable, strong for process, memory, concurrency, persistence. |
| CS-B10 | Aho, Lam, Sethi, Ullman, Compilers: Principles, Techniques, and Tools | Classic/modern book | A | 3 | Bibliographic candidate | III.2, III.5 | Standard compiler reference. |
| CS-B11 | Hopcroft, Motwani, Ullman, Introduction to Automata Theory, Languages, and Computation | Classic/modern book | A | 2-3 | Bibliographic candidate | III.4 | Standard automata/formal-languages text. |
| CS-B12 | Silberschatz, Korth, Sudarshan, Database System Concepts | Modern book | A | 2-3 | Bibliographic candidate | III.10 | Standard database textbook. |
| CS-B13 | Fowler, Refactoring; Martin, Clean Code; Beck, Test-Driven Development | Modern practice books | B | 2 | Bibliographic candidate | III.6 | Useful for testing/design vocabulary, not a substitute for official source. |
| CS-V1 | MIT OCW 18.404J video lectures | Video | A | 2-3 | Verified online | III.4 | High-quality theory-of-computation lectures. |
| CS-V2 | MIT 6.006 video lectures | Video | A | 2 | Verified online | II.4, II.5, II.10, software prerequisites | Excellent for algorithmic foundations. |
| CS-V3 | Public compiler lectures from Stanford CS143 | Video/lecture materials | B | 3 | Verified course page | III.2, III.5 | Good pipeline structure; availability may vary by term. |
| CS-A1 | Hoare, An Axiomatic Basis for Computer Programming | Article | A | 4 | Bibliographic candidate | III.6 | Foundational verification article. |
| CS-A2 | Codd, A Relational Model of Data for Large Shared Data Banks | Article | A | 4 | Bibliographic candidate | III.10 | Foundational database article. |
| CS-A3 | Brooks, No Silver Bullet | Article | B | 3 | Bibliographic candidate | III.6 | Classic software-engineering perspective. |
| CS-A4 | McCarthy, Programs with Common Sense | Article | B | 3 | Bibliographic candidate | III.8 | Classic AI/knowledge-representation source. |

## Topic-by-topic map

### I. Numerical methods

| Topic | Modern books | Classic books | University courses | Videos | Articles | Quality and level | Recommended reading order |
|---|---|---|---|---|---|---|---|
| I.1 Interpolation, approximation, least squares, splines, uniform and Hilbert-space best approximation | NM-B2, NM-B1, NM-B9 | NM-B5, NM-B6, NM-B7, NM-B8 | NM-U1 | NM-V1, NM-V2 | Approximation-theory classics as needed | A; level 3-4 | NM-U1 overview -> NM-B5/NM-B6 for exam terminology -> NM-B2 for approximation -> NM-B1 for least squares -> NM-B8 for Hilbert-space bridge. |
| I.2 Numerical differentiation | NM-B9, NM-B11 | NM-B5, NM-B6, NM-B7 | NM-U1 | NM-V1 | Error-analysis references in NM-B11 | A; level 2-3 | NM-U1 -> NM-B5/NM-B6 -> NM-B11 for total error and roundoff. |
| I.3 Numerical integration | NM-B9, NM-B2, NM-B10 | NM-B5, NM-B6, NM-B7 | NM-U1 | NM-V1 | Gaussian quadrature classics if needed | A; level 3 | NM-U1 -> NM-B5/NM-B6 -> NM-B10/NM-B9 -> NM-B2 for approximation connection. |
| I.4 Iterative methods of linear algebra | NM-B1, NM-B11, NM-B3 | NM-B5, NM-B6 | NM-U1 | NM-V1 | Classical iterative-method papers if needed | A; level 3-4 | P3/P4 repair -> NM-B1 -> NM-B5/NM-B6 for exam style -> NM-B11 for stability/conditioning -> NM-B3 for sparse/PDE context. |
| I.5 ODE IVP methods, Runge-Kutta, stiffness, multistep | NM-B4, NM-B3, NM-B9 | NM-B5, NM-B6 | NM-U1 | NM-V1 | NM-A1, NM-A3 | A; level 4 | NM-U1 -> NM-B5/NM-B6 -> NM-B3 chapters on IVP/stability -> NM-B4 for full theory -> NM-A1/NM-A3 only after textbook mastery. |
| I.6 Difference schemes for ODE BVP | NM-B3 | NM-B5, NM-B6 | NM-U2 | MIT PDE course materials | NM-A2 | A; level 4 | NM-B5/NM-B6 -> NM-B3 part I -> NM-U2 -> NM-A2 for theorem provenance. |
| I.7 Poisson Dirichlet problem and elliptic schemes | NM-B3 | NM-B5, NM-B6 | NM-U2 | MIT PDE course materials | NM-A2 | A; level 4-5 | PDE prerequisite -> NM-B3 elliptic chapters -> NM-U2 -> NM-B5/NM-B6 exam terminology. |
| I.8 Heat equation and parabolic schemes | NM-B3 | NM-B5, NM-B6 | NM-U2 | MIT PDE course materials | NM-A2, NM-A3 | A; level 4-5 | ODE stability -> NM-B3 diffusion/parabolic chapters -> NM-U2 -> NM-A3 for CFL/stability history. |
| I.9 Integral-interpolation, Bubnov-Galerkin, FEM, Ritz | NM-B3, FEM candidate sources | NM-B8, NM-B5, NM-B6 | NM-U2 | MIT PDE course materials | NM-A4 | A; level 5 | Hilbert/variational prerequisite -> NM-B8 -> NM-U2 FEM sections -> NM-B5/NM-B6 -> NM-A4 for historical source. |
| I.10 Nonlinear equations and systems | NM-B9, NM-B10 | NM-B5, NM-B6 | NM-U1 | NM-V1 | Newton/fixed-point classic references if needed | A; level 3-4 | NM-U1 -> NM-B5/NM-B6 -> NM-B10/NM-B9 -> connect to optimization sources for systems. |

### II. Discrete mathematics and mathematical modeling

| Topic | Modern books | Classic books | University courses | Videos | Articles | Quality and level | Recommended reading order |
|---|---|---|---|---|---|---|---|
| II.1 Set algebra, Cantor-Bernstein, equations in set algebra | DM-B4 | Official discrete notes/source candidates | DM-U1 | MIT/OCW discrete videos if available | Cantor-Bernstein proof references | B; level 2-3 | DM-B4 bridge -> DM-U1 -> official exam-style notes if found. |
| II.2 Boolean algebra, Zhegalkin algebra, normal forms, Post theorem | DM-B4, CS-B11 | Shauцukova L13 | DM-U1, CS-U5 | CS-U5 if relevant | Post theorem original/survey candidates | B; level 3-4 | P2 repair -> L13 -> DM-B4/CS-B11 -> CS-U5 for automata/logic context. |
| II.3 Linear optimization and simplex | DM-B6, DM-B5 | Dantzig/simplex classics | DM-U3 | DM-V2 | DM-A1 | A; level 3-4 | DM-B5 official -> DM-B6 for convex/dual/KKT framing -> DM-U3 -> DM-A1 if historical depth needed. |
| II.4 Knapsack, TSP, assignment | DM-B3, DM-B2 | Knuth TAOCP | DM-U2, DM-U1 | DM-V1 | NP-hardness/classic combinatorial optimization papers | A; level 3-4 | DM-U2 -> DM-B3 -> DM-B2 for deeper combinatorial reference -> official modeling examples. |
| II.5 Graphs and graph optimization | DM-B1, DM-B3 | DM-B2 | DM-U1, DM-U2 | DM-V1 | Graph-theory classics as needed | A; level 3-5 | DM-B1 official -> DM-U1/DM-U2 -> DM-B3 for algorithms -> DM-B2 for advanced reference. |
| II.6 Nonsmooth convex KKT | DM-B6, DM-B5 | Kuhn-Tucker originals | DM-U3 | DM-V2 | DM-A2 | A; level 4-5 | Convexity prerequisite -> DM-B5 -> DM-B6 -> DM-U3 -> DM-A2 for provenance. |
| II.7 Pontryagin maximum principle | DM-B8, DM-B10, DM-B12 | Pontryagin original sources | Optimal-control course candidates | Selected public lectures | DM-A4, DM-A5 | A; level 5 | ODE/control prerequisite -> DM-B8 official -> DM-B10/DM-B12 -> DM-A5 tutorial -> DM-A4 only for historical depth. |
| II.8 Minimax and optimal extremum search | DM-B9, DM-B6, DM-B3 | Game/minimax classics | DM-U2, DM-U3 | DM-V1, DM-V2 | Minimax/search classics | B; level 3-4 | DM-B9 official -> DM-B3 algorithmic search -> DM-B6 convex/minimax framing -> targeted papers if needed. |
| II.9 Penalty function methods | DM-B9, DM-B6, DM-B5 | Classical penalty-method papers | DM-U3 | DM-V2 | Augmented Lagrangian/penalty classics | A; level 4 | DM-B5 -> DM-B9 official -> DM-B6 -> classic papers only after formulas are stable. |
| II.10 Dynamic programming and Bellman principle | DM-B7, DM-B3 | Bellman classics | DM-U2 | DM-V1 | DM-A3 | A; level 3-4 | DM-U2 -> DM-B3 DP chapters -> DM-B7 -> DM-A3 for original principle. |
| II.11 Learning, game, behavior, perceptron, automata/Markov models | DM-B7, DM-B11, DM-B12 | DM-B10, perceptron/Markov classics | CS-U4, CS-U5, DM-U2 | CS-V1, DM-V1 | Perceptron and Markov-decision-process classics | B; level 4-5 | P10/P13 prerequisites -> DM-B11/DM-B12 official -> CS-U4/CS-U5 automata support -> DM-B7 for Markov/dynamic-programming bridge. |

### III. Mathematical software for computers

| Topic | Modern books | Classic books | University courses | Videos | Articles | Quality and level | Recommended reading order |
|---|---|---|---|---|---|---|---|
| III.1 OS kernel functions, processes, interrupts | CS-B9 | CS-B1, xv6 materials | CS-U1 | MIT/xv6 lectures where available | OS design papers as needed | A; level 2-3 | CS-B1 official -> CS-B9 for modern clarity -> CS-U1 for kernel/process/interrupt detail. |
| III.2 High-level languages, compilers, interpreters | CS-B10 | CS-B6 | CS-U3 | CS-V3 | Compiler/interpreter teaching papers | A; level 3 | CS-B6 official -> CS-U3 -> CS-B10. |
| III.3 OOP and parallel programming | CS-B3, CS-B4 | Booch classic | CS-U2 plus parallel course candidates | Selected university videos | OpenMP and OOP design articles as needed | B; level 2-3 | CS-B3 official -> CS-B4 official -> CS-U2 for software-construction discipline. |
| III.4 Formal languages, grammars, finite automata | CS-B11, CS-B5 | Classic automata texts | CS-U4, CS-U5 | CS-V1 | Automata classics | A; level 2-3 | CS-B5 official -> CS-U5 -> CS-U4 -> CS-B11. |
| III.5 Object-code generation, linking, loading, interlanguage interfaces | CS-B10, CS-B6 | Systems classics | CS-U3, CS-U1 | CS-V3 | Linker/loader classic references | A; level 3-4 | CS-B6 official -> CS-U3 code generation/runtime -> CS-U1 loading/system interaction -> CS-B10. |
| III.6 Software technology, design, debugging, testing, verification, CASE | CS-B6, CS-B13 | CS-A1, Brooks | CS-U2 | MIT software-construction videos/materials | CS-A1, CS-A3 | B; level 2-3 | CS-B6 official -> CS-U2 -> CS-A1 for verification -> CS-A3 for software-engineering realism. |
| III.7 OOP technology: class, object, inheritance | CS-B3 | Booch classic | CS-U2 | Software-construction videos/materials | OOP design papers if needed | A; level 2 | CS-B3 official -> CS-U2 exercises/materials -> concise oral summary source. |
| III.8 Expert systems and knowledge representation | CS-B2, AI/KR candidate textbooks | McCarthy/classic AI sources | AI course candidates | Public AI/KR lectures | CS-A4 | B; level 3 | CS-B2 official if chapters cover it -> candidate KR textbook -> CS-A4 for historical context. |
| III.9 Multimedia, hypermedia, hypertext, intelligent tutoring systems | CS-B7 | Hypertext/ITS classic candidates | HCI/multimedia course candidates | Public course videos | Hypertext/ITS survey papers | C-B; level 2 | CS-B7 official -> concise survey sources -> only enough for exam-level oral coverage. |
| III.10 DBMS, logical/physical organization, architecture, data models | CS-B8, CS-B12 | Codd classic | CS-U6 | Database course videos if available | CS-A2 | A; level 2-3 | CS-B8 official -> CS-U6 -> CS-B12 -> CS-A2 for relational-model provenance. |

## Global reading order

1. Official university bibliography for terminology and exam alignment: NM-B5, NM-B6, DM-B1, DM-B5, DM-B8, DM-B9, CS-B1-CS-B8.
2. Open university courses for structure and exercises: NM-U1, DM-U1, DM-U2, CS-U1-CS-U6.
3. Modern rigorous books for weak or high-risk topics: NM-B1-NM-B4, DM-B6-DM-B7, CS-B9-CS-B12.
4. Videos only as reinforcement, especially for algorithms, theory of computation, numerical analysis, and convex optimization.
5. Articles only after textbook-level understanding is stable, mainly to support oral answers about origins or theorem assumptions.

## Source gaps to fill later

- A verified Russian or university-aligned source for Boolean algebra with Zhegalkin algebra and Post theorem.
- A compact source for expert systems and knowledge representation aligned with the older syllabus wording.
- A compact source for multimedia/hypermedia/intelligent tutoring systems aligned with the official wording.
- A verified current source for CASE technology if examiners still ask it explicitly.
- Past entrance-exam questions to calibrate depth and reduce over-reading.

## Subagent-verified additions to verify locally before final citation

- Quarteroni, Sacco, Saleri, `Numerical Mathematics`, 2nd ed., Springer, 2007, DOI `10.1007/b98885`.
- Diestel, `Graph Theory`, 6th ed., Springer, 2025.
- CLRS, `Introduction to Algorithms`, 4th ed., MIT Press, 2022.
- Russell and Norvig, `Artificial Intelligence: A Modern Approach`, 4th US ed.
- Arpaci-Dusseau and Arpaci-Dusseau, `Operating Systems: Three Easy Pieces`, version 1.10, 2023.
- Silberschatz, Korth, Sudarshan, `Database System Concepts`, 7th ed., 2019.
- Candidate additions for future verification: Hairer/Wanner `Solving ODEs II`, Brenner/Scott FEM, Liberzon or Kirk optimal control, Sommerville/Pressman/SWEBOK for software engineering, Brachman/Levesque for knowledge representation, targeted ITS/hypermedia surveys.
