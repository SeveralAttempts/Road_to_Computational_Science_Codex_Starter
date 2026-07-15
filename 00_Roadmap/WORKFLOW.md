# Lightweight workflow

Initialization date: 2026-07-15.

## Operating principle

Use the smallest number of agents needed for the current learning decision. The default is one manager plus one bounded topic workflow. Do not spawn all subagents by default.

## Manager role

The Learning Architect maintains:

- roadmap;
- dependency map;
- topic inventory;
- progress register;
- diagnostic and review rhythm;
- agent delegation decisions.

## Normal study loop

1. Choose one bounded topic from `TOPIC_INVENTORY.md`.
2. Check prerequisites in `DEPENDENCY_MAP.md`.
3. Create or update the topic files from `09_Templates/TOPIC_TEMPLATE.md`.
4. Run one study session using `09_Templates/SESSION_TEMPLATE.md`.
5. Record mistakes and durable conclusions.
6. Update `PROGRESS.md` only with evidence.
7. Schedule spaced review.

## Agent delegation rules

| Need | Agent | When to use |
|---|---|---|
| Verify sources or official syllabus claims | `source_researcher` | Before adding bibliography, claiming coverage, or choosing primary references. |
| Check mathematical correctness | `mathematical_critic` | Before treating derivations, theorem statements, stability claims, or rubrics as reliable. |
| Learn a bounded topic | `teacher` | When the learner asks to study one topic. |
| Practice oral examination | `examiner` | After the learner has attempted definitions and problems. |
| Implement numerical methods in C# | `csharp_practitioner` | When a method has a clear algorithmic form and test target. |
| Connect to research | `research_mentor` | After the core theory is stable, not during first exposure. |

## Anti-swarm safeguards

- Do not delegate routine session logging.
- Do not ask multiple agents to produce the same chapter.
- Do not use research mentoring to compensate for missing foundations.
- Do not let source lists become unverified reading hoards.
- Do not let implementation start before the mathematical objective is clear.
- Do not mark a topic complete because an agent produced notes.

## Weekly review

Each week, update:

- actual hours;
- topics touched;
- problems solved;
- oral answers attempted;
- implementations and tests completed;
- misconceptions discovered;
- plan adjustments.

## Monthly review

Every fourth week:

- reconcile progress with the dependency map;
- move weak prerequisites earlier;
- reduce scope if workload is unsustainable;
- check whether official syllabus mapping has changed;
- decide whether a mock oral or written exam is needed.
