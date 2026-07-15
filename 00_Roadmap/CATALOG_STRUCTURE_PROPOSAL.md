# Catalog structure proposal

Design date: 2026-07-15.

## Current assessment

The current structure is usable:

- `01_Mathematical_Foundations/`
- `02_Numerical_Methods/`
- `03_Discrete_Optimization/`
- `04_Computer_Science/`
- `05_Computational_Practice/`
- `06_Exam_Preparation/`
- `07_Sources/`
- `08_Sessions/`
- `09_Templates/`

## Insufficiencies

The official syllabus names "Дискретная математика и математическое моделирование", but the current folder `03_Discrete_Optimization/` hides the modeling component.

The official specialty includes "комплексы программ"; current `04_Computer_Science/` is acceptable, but topic ownership must remain conceptual and exam-oriented, not C#-implementation-oriented.

## Recommended change

Recommended, but not performed during this design pass:

- Rename `03_Discrete_Optimization/` to `03_Discrete_Modeling_Optimization/`.

Reasons:

- better match to official block II;
- prevents mathematical modeling from being swallowed by optimization;
- keeps graph theory, optimization, control, dynamic programming, game/Markov models, and model formulation in one block.

## Changes not recommended now

- Do not create all topic subfolders yet.
- Do not split `04_Computer_Science/` unless block III becomes too large during study.
- Do not create a separate C# curriculum folder as an exam requirement.
- Do not create research-topic folders until the referat direction is selected.
