# Source registry

Initialization date: 2026-07-15.
Official syllabus integrated: 2026-07-15.

## Source status vocabulary

- Provided official: supplied by the user as official entrance-exam material.
- Provided bibliography: supplied by the user as university-provided preparation literature.
- Externally verified: independently checked against a public source.
- Candidate: plausible but not yet verified or not yet assigned.

## Official documents

| Source | Status | Use | Notes |
|---|---|---|---|
| Official entrance-exam syllabus for "Математическое моделирование, численные методы и комплексы программ" | Provided official | Authoritative exam scope | Stored in `07_Sources/OFFICIAL_SYLLABUS.md`; not externally verified during integration. |
| Referat requirements from the same provided program | Provided official | Research-essay planning | Stored in `07_Sources/OFFICIAL_SYLLABUS.md` and mapped in `SYLLABUS_MAP.md`. |
| Admissions site `http://priemphd.unn.ru/` | Provided URL | Submission schedule/address context | Not browsed or verified during integration. |

## University-provided literature

| ID | Source | Primary use | Status |
|---|---|---|---|
| L1 | Самарский А.А., Гулин А.В. Численные методы. М.: Наука, 1989. | Numerical methods core, schemes, ODE/PDE numerics | Provided bibliography |
| L2 | Бахвалов Н.С., Жидков Н.П., Кобельков Г.М. Численные методы. М.: Наука, 1987. | Numerical methods core | Provided bibliography |
| L3 | Березин И.С., Жидков Н.П. Методы вычислений. Т.1. М.: Физматгиз, 1966. | Computation methods, interpolation/quadrature foundations | Provided bibliography |
| L4 | Коллатц Л. Функциональный анализ и вычислительная математика. М.: Мир, 1969. | Functional analysis, approximation, numerical mathematics | Provided bibliography |
| L5 | Емеличев В.А., Мельников О.И., Сарванов В.И., Тышкевич Р.И. Лекции по теории графов. М.: Наука, 1990. | Graph theory | Provided bibliography |
| L6 | Карманов В.Г. Математическое программирование. М.: Наука, 2000. | Linear/nonlinear programming, KKT, penalty methods | Provided bibliography |
| L7 | Алексеев В.М., Тихомиров В.М., Фомин С.В. Оптимальное управление. М.: Наука, 1979. | Pontryagin principle, optimal control | Provided bibliography |
| L8 | Васильев Ф.П. Численные методы решения экстремальных задач. М.: Наука, 1982. | Numerical optimization, minimax/search, penalty methods | Provided bibliography |
| L9 | Моисеев Н.Н. Элементы теории оптимальных систем. М.: Наука, 1975. | Optimal systems and modeling | Provided bibliography |
| L10 | Неймарк Ю.И., Коган Н.Я., Савельев В.П. Динамические модели теории управления. М.: Наука, 1985. | Dynamic models, games/behavior/control | Provided bibliography |
| L11 | Неймарк Ю.И. Динамические системы и управляемые процессы. М.: Наука, 1978. | Dynamic systems and controlled processes | Provided bibliography |
| L12 | Олифер В.Г., Олифер Н.А. Сетевые операционные системы. СПб.: Питер, 2003. | Operating systems and network OS concepts | Provided bibliography |
| L13 | Шауцукова Л.З. Информатика. Теория (с задачами и решениями). Гл.6-7. М.: Просвещение, 2000. | CS theory topics from provided chapters | Provided bibliography |
| L14 | Буч Г. Объектно-ориентированный анализ и проектирование с примерами приложений на C++. 2-е изд. М., СПб.: Бином, Невский диалект, 1998. | OOP concepts | Provided bibliography |
| L15 | Антонов А.С. Параллельное программирование с использованием технологии OpenMP. М.: Изд-во МГУ, 2009. | Parallel programming | Provided bibliography |
| L16 | Мастихина А.А. Формальные языки и автоматы. МГТУ им. Н.Э. Баумана, 2011. | Formal languages and automata | Provided bibliography |
| L17 | Одинцов И.О. Профессиональное программирование. Системный подход. 2-е изд. СПб.: БХВ-Петербург, 2004. | Software engineering and programming systems | Provided bibliography |
| L18 | Лаборатория систем мультимедиа МарГТУ. Программные средства гипермедиа. | Hypermedia and related software | Provided bibliography |
| L19 | Кузнецов С.Д. Основы баз данных. 2-е изд. М.: ИНТУИТ; БИНОМ, 2007. | Database systems | Provided bibliography |

## Preliminary literature-to-syllabus map

| Syllabus block | Primary provided sources |
|---|---|
| I.1-I.10 Numerical methods | L1, L2, L3, L4 |
| II.1-II.2 Set and logic algebra | L13 plus future verified discrete-math source if needed |
| II.3, II.6, II.8-II.10 Optimization and dynamic programming | L6, L8, L9 |
| II.4-II.5 Graphs and combinatorial optimization | L5 plus L6/L8 for optimization |
| II.7 Optimal control | L7, L9, L10, L11 |
| II.11 Learning, game, behavior, Markov models | L10, L11 plus future verified probability/Markov source if needed |
| III.1 Operating systems | L12 |
| III.2, III.5 Languages, compilers, linking/loading | L17 plus future compiler source if needed |
| III.3, III.7 OOP and parallel programming | L14, L15 |
| III.4 Formal languages and automata | L16 |
| III.6 Software engineering/testing/verification | L17 |
| III.8 Expert systems and knowledge representation | Future verified source needed unless L13 covers it sufficiently |
| III.9 Multimedia/hypermedia | L18 |
| III.10 Databases | L19 |

## Verification workflow

1. Treat the provided syllabus as controlling for project planning.
2. Before quoting or citing a source in final notes, verify its bibliographic details or label it `Provided bibliography`.
3. Do not invent page ranges.
4. For each topic, assign source readings only after the topic enters `Reconnaissance`.
5. Use `source_researcher` before replacing or supplementing the university-provided literature.
