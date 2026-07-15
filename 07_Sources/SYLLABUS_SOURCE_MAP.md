# Syllabus source map

Research date: 2026-07-15.

Scope: source mapping only. No teaching notes.

Status vocabulary:

- Verified online: source or official course page checked.
- Provided bibliography: source supplied by the university list.
- Candidate/unverified: credible source, needs bibliographic verification before final citation.

## I. Численные методы

| Item | Primary source | Secondary source | Practice/course | Video | Article/paper | Coverage gaps |
|---|---|---|---|---|---|---|
| I.1 | Samarskii/Gulin; Bakhvalov/Zhidkov/Kobelkov | Trefethen ATAP; Trefethen/Bau; Collatz | MIT OCW 18.330 | Trefethen ATAP videos; MIT OCW resources | Approximation-theory classics | Need exact exam depth for uniform approximation and Hilbert-space best approximation. |
| I.2 | Samarskii/Gulin; Bakhvalov/Zhidkov/Kobelkov | Quarteroni/Sacco/Saleri; Higham | MIT OCW 18.330 | MIT OCW resources | Error-analysis references | Need emphasis on total error, truncation plus roundoff. |
| I.3 | Samarskii/Gulin; Bakhvalov/Zhidkov/Kobelkov | Atkinson; Quarteroni/Sacco/Saleri | MIT OCW 18.330 | MIT OCW resources | Gaussian quadrature classics | Need exact role of highest algebraic accuracy. |
| I.4 | Trefethen/Bau; Samarskii/Gulin | Higham; LeVeque | MIT OCW 18.330 | MIT OCW resources | Iterative-method classics | Need exam-specific examples of slow and fast methods. |
| I.5 | Hairer/Norsett/Wanner I; Samarskii/Gulin | Hairer/Wanner II candidate for stiff systems; LeVeque | MIT OCW 18.330 | MIT OCW resources | Dahlquist, CFL | Verify Hairer/Wanner II edition. |
| I.6 | LeVeque; Samarskii/Gulin | Bakhvalov/Zhidkov/Kobelkov | MIT OCW 16.920J | MIT PDE resources | Lax equivalence sources | Need exam-level proof style for ODE BVP example. |
| I.7 | LeVeque; Samarskii/Gulin | MIT OCW 16.920J notes | MIT OCW 16.920J | MIT PDE resources | Maximum-principle references | Need concise source for discrete maximum principle. |
| I.8 | LeVeque; Samarskii/Gulin | Hairer stability background | MIT OCW 16.920J | MIT PDE resources | CFL/stability papers | Need separation-of-variables-for-schemes source. |
| I.9 | Collatz; Samarskii/Gulin | Brenner/Scott candidate; MIT OCW 16.920J | MIT OCW 16.920J | MIT PDE resources | FEM/Ritz/Galerkin classic sources | Verify best FEM theory source and choose readable first-pass alternative. |
| I.10 | Samarskii/Gulin; Bakhvalov/Zhidkov/Kobelkov | Quarteroni/Sacco/Saleri; Atkinson | MIT OCW 18.330 | MIT OCW resources | Newton/fixed-point classics | Need system-level convergence assumptions. |

## II. Дискретная математика и математическое моделирование

| Item | Primary source | Secondary source | Practice/course | Video | Article/paper | Coverage gaps |
|---|---|---|---|---|---|---|
| II.1 | Shauцukova candidate; Hammack candidate | Rosen candidate | MIT OCW 18.310 | MIT/OCW discrete resources | Cantor-Bernstein references | Need Russian-aligned source for equations in set algebra. |
| II.2 | Shauцukova; specialized Russian discrete source needed | Hopcroft/Motwani/Ullman for automata context | MIT OCW 18.310; MIT OCW 6.045J | MIT OCW 6.045J resources | Post theorem source | Zhegalkin algebra and Post theorem need targeted source. |
| II.3 | Karmanov | Boyd/Vandenberghe; Dantzig classic | Stanford EE364A/Boyd materials | Boyd lectures/materials | Dantzig simplex papers | Need simplex-specific source beyond convex optimization. |
| II.4 | CLRS; Knuth | Vasilev for extremal problems | MIT OCW 6.006 | MIT 6.006 videos | NP-hardness/combinatorial optimization classics | Need concise modeling source for assignment/knapsack/TSP. |
| II.5 | Emelichev et al.; Diestel | CLRS; Knuth | MIT OCW 18.310; MIT OCW 6.006 | MIT 6.006 videos | Graph-theory classics | Need coding of trees source in Russian exam style. |
| II.6 | Karmanov | Boyd/Vandenberghe; nonsmooth convex analysis candidate | Stanford EE364A | Boyd materials | Kuhn-Tucker paper | Need nonsmooth KKT with subgradient conditions. |
| II.7 | Alekseev/Tikhomirov/Fomin | Kirk/Liberzon candidates; Moiseev | Optimal-control course candidate | Public optimal-control lectures | Pontryagin originals; tutorial PMP article | Verify modern accessible control text. |
| II.8 | Vasilev | Boyd/Vandenberghe; CLRS | MIT 6.006; Stanford EE364A | MIT/Boyd materials | Minimax/search classics | Clarify "best guaranteed result" expected terminology. |
| II.9 | Vasilev; Karmanov | Boyd/Vandenberghe | Stanford EE364A | Boyd materials | Penalty/augmented-Lagrangian classics | Need exact theorem depth for penalty functions. |
| II.10 | Bertsekas candidate | CLRS | MIT 6.006 | MIT 6.006 videos | Bellman classics | Verify Bertsekas edition and accessible source. |
| II.11 | Neimark/Kogan/Saveliev; Neimark | AIMA; Bertsekas candidate | MIT 18.404J/6.045J for automata; AI course candidate | MIT theory videos | Perceptron/Markov/game classics | Need perceptron-as-dynamical-system source. |

## III. Математическое обеспечение ЭВМ

| Item | Primary source | Secondary source | Practice/course | Video | Article/paper | Coverage gaps |
|---|---|---|---|---|---|---|
| III.1 | Olifer/Olifer | OSTEP; Tanenbaum/Bos candidate | MIT OCW 6.828 | MIT OCW resources | OS design classics | Need old "jobs" terminology if exam uses it. |
| III.2 | Odintsov | Aho/Lam/Sethi/Ullman candidate | Stanford CS143 | Stanford CS143 materials | Compiler teaching papers | Verify exact compiler source edition. |
| III.3 | Booch; Antonov | Software construction sources | MIT OCW 6.005 | MIT software resources | OOP/parallel classics | Need language-neutral parallel programming summary. |
| III.4 | Mastikhina | Sipser; Hopcroft/Motwani/Ullman | MIT OCW 18.404J; MIT OCW 6.045J | MIT theory videos | Automata classics | Official item is narrower than full theory of computation. |
| III.5 | Odintsov; compiler sources | CS143; OS linking/loading sources | Stanford CS143; MIT 6.828 | Stanford/MIT resources | Linker/loader references | Need interlanguage-interface source. |
| III.6 | Odintsov | Sommerville/Pressman/SWEBOK candidates | MIT OCW 6.005 | MIT resources | Hoare; Brooks | Need CASE technology source. |
| III.7 | Booch | MIT 6.005 materials | MIT OCW 6.005 | MIT resources | OOP design papers | Good coverage likely from official source. |
| III.8 | Shauцukova if relevant | AIMA; Brachman/Levesque candidate | AI course candidate | Public AI/KR lectures | McCarthy; expert-system classics | Need older expert-system architecture source. |
| III.9 | Mari hypermedia lectures | Multimedia/ITS survey candidates | HCI/multimedia course candidate | Public course videos | Brusilovsky ITS surveys | Needs targeted verification. |
| III.10 | Kuznetsov | Database System Concepts; MIT 6.830 | MIT OCW 6.830 | Database course videos | Codd relational model | Need historical network and hierarchical model source. |

## Referat

| Item | Primary source | Secondary source | Practice/course | Video | Article/paper | Coverage gaps |
|---|---|---|---|---|---|---|
| Referat | Official referat requirements | Sources from selected technical lane | University writing/research-method materials | Optional | Recent papers after topic selection | Cannot map recent research literature before choosing direction. |

