# Dependency graph

Design date: 2026-07-15.

This graph is for sequencing and remediation decisions. It is not a teaching note.

## Mermaid overview

```mermaid
flowchart TD
  P1["P1 Proof methods"] --> P2["P2 Sets, relations, logic"]
  P1 --> D1["D1 Set algebra"]
  P1 --> D2["D2 Boolean algebra and Post"]
  P1 --> D5["D5 Graph theory"]
  P1 --> C4["C4 Formal languages and automata"]

  P2 --> D1
  P2 --> D2
  P2 --> D5
  P2 --> C4
  P2 --> C8["C8 Expert systems and knowledge representation"]

  P3["P3 Linear algebra"] --> P4["P4 Norms, inner products, conditioning"]
  P3 --> N1["N1 Interpolation and approximation"]
  P3 --> N4["N4 Iterative numerical linear algebra"]
  P3 --> N10["N10 Nonlinear equations"]
  P3 --> D3["D3 Linear programming and simplex"]
  P3 --> D11["D11 Learning/game/Markov models"]

  P5["P5 Analysis and Taylor"] --> N1
  P5 --> N2["N2 Numerical differentiation"]
  P5 --> N3["N3 Numerical quadrature"]
  P5 --> N5["N5 ODE IVP methods"]
  P5 --> N10
  P5 --> P6["P6 Multivariable calculus and convexity"]

  P4 --> N4
  P4 --> N6["N6 ODE BVP difference schemes"]
  P4 --> N9["N9 Variational and FEM methods"]

  P6 --> D3
  P6 --> D6["D6 Nonsmooth KKT"]
  P6 --> D9["D9 Penalty methods"]

  P7["P7 ODE foundations"] --> N5
  P7 --> N6
  P7 --> D7["D7 Pontryagin principle"]
  P7 --> P8["P8 PDE and mathematical-physics basics"]

  P8 --> N7["N7 Elliptic PDE schemes"]
  P8 --> N8["N8 Parabolic PDE schemes"]
  P8 --> N9

  P9["P9 Hilbert and variational basics"] --> N1
  P9 --> N9

  N1 --> N3
  N1 --> N9
  N5 --> N6
  N5 --> N8
  N6 --> N7
  N6 --> N8

  P12["P12 Algorithms and data structures"] --> D4["D4 Combinatorial optimization"]
  P12 --> D5
  P12 --> D8["D8 Minimax and optimal search"]
  P12 --> D10["D10 Dynamic programming"]
  P12 --> C10["C10 Database systems"]

  D5 --> D4
  D5 --> D8
  D3 --> D6
  D3 --> D8
  D6 --> D7
  D6 --> D9
  N10 --> D9
  P10["P10 Probability and Markov basics"] --> D11
  C4 --> D11

  P11["P11 Programming and architecture basics"] --> C1["C1 Operating systems"]
  P11 --> C2["C2 Compilers and interpreters"]
  P11 --> C3["C3 OOP and parallel programming"]
  P11 --> C6["C6 Software engineering/testing"]
  P11 --> C7["C7 OOP model"]
  P11 --> C9["C9 Multimedia/hypermedia/ITS"]
  P11 --> C10
  C1 --> C5["C5 Translation, linking, loading"]
  C2 --> C5
  C3 --> C7
  C6 --> C9

  P13["P13 Mathematical modeling basics"] --> D3
  P13 --> D4
  P13 --> D7
  P13 --> D8
  P13 --> D10
  P13 --> D11
  P13 --> R1["R1 Referat"]
```

## Gate graph

| Gate | Enables |
|---|---|
| G1 Proof and notation | D1, D2, D5, C4, convergence-theorem work |
| G2 Linear algebra and norms | N1, N4, D3, D6, conditioning-heavy work |
| G3 Analysis and Taylor | N2, N3, N5, N10 |
| G4 ODE foundations | N5, N6, D7 |
| G5 Modeling basics | D3, D4, D7, D8, D10, D11, R1 |
| G6 Software basics | C1-C10 |
| G7 PDE and variational basics | N7, N8, N9 |

## Critical path

The longest high-risk path is:

P1/P3/P5 -> P4/P7/P8/P9 -> N5/N6 -> N7/N8/N9 -> final numerical-method readiness.

The second high-risk path is:

P1/P2/P3/P6/P13 -> D3 -> D6 -> D7/D9 -> optimization and control readiness.

The broadest recall path is:

P11/P12/P2 -> C1-C10 -> block III oral readiness.
