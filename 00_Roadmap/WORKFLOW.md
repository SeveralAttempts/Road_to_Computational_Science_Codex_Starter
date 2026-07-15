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

1. Choose one bounded Learning Unit from `Learning_Unit_Index.md`.
2. Check prerequisites in `DEPENDENCY_MAP.md`.
3. Check the active focus in `Current_Focus.md`.
4. Check the official item in `SYLLABUS_MAP.md`, if applicable.
5. Use `09_Templates/LEARNING_UNIT_TEMPLATE.md` if a Learning Unit file is needed.
6. Run one bounded study session.
7. Close the session using `09_Templates/SESSION_CLOSING_TEMPLATE.md`.
8. Update state files, progress, history, study log, and knowledge graph as required.
9. Schedule spaced review.

## Agent delegation rules

| Need | Agent | When to use |
|---|---|---|
| Verify sources or official syllabus claims | `source_researcher` | Before adding bibliography, claiming coverage, or choosing primary references. |
| Check mathematical correctness | `mathematical_critic` | Before treating derivations, theorem statements, stability claims, or rubrics as reliable. |
| Learn a bounded topic | `teacher` | When the learner asks to study one topic. |
| Practice oral examination | `examiner` | After the learner has attempted definitions and problems. |
| Implement numerical methods in C# | `csharp_practitioner` | When a method has a clear algorithmic form and test target. |
| Connect to research | `research_mentor` | After the core theory is stable, not during first exposure. |
| Redesign curriculum or split Learning Units | `curriculum_designer` | When roadmap, recovery plan, gates, workload, or Learning Unit order changes. |
| Persist state or recover session | `state_manager` | After every learning session and during recovery. |
| Update concept graph | `knowledge_graph_manager` | When new concepts or relationships are introduced. |

## Anti-swarm safeguards

- Do not delegate routine session logging.
- Do not ask multiple agents to produce the same chapter.
- Do not use research mentoring to compensate for missing foundations.
- Do not let source lists become unverified reading hoards.
- Do not let implementation start before the mathematical objective is clear.
- Do not mark a topic complete because an agent produced notes.
- Do not let mathematical modeling disappear into numerical methods; model formulation has its own evidence.
- Do not reduce the official computer-software block to C# snippets; C# is only a practice vehicle unless an official item requires it.
- Do not close a learning session only in chat.
- Do not merge `DEPENDENCY_MAP.md` and `Knowledge_Graph.md`.
- Do not create a large topic as one Learning Unit when it contains multiple independent ideas.

## Session closing

After every substantive learning session, update at minimum:

- the active Learning Unit status/evidence;
- `Current_State.md`;
- `Current_Focus.md`;
- `Next_Action.md`;
- `Recovery_State.md`;
- `PROGRESS.md`;
- `Learning_History.md`;
- `Study_Log.md`;
- a session file in `10_Sessions/`;
- `Knowledge_Graph.md` and `Concept_Index.md` if concepts changed.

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
