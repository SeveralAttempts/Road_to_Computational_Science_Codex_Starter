# Interaction Protocol

Version: 1.0
Created: 2026-07-15

Purpose: hide internal project mechanics behind four user-level commands.

The user interacts with the educational system through intentions, not internal file names, agent names, or recovery procedures.

## Main rule

The Learning Architect is responsible for internal orchestration:

- recovery;
- state checks;
- subagent selection;
- Learning Unit selection;
- Knowledge Graph updates;
- session closing;
- progress and history updates.

The user does not need to manually invoke Recovery Mode, State Manager, Knowledge Graph Manager, or any other internal role.

## Command 1: "Давай продолжим."

This is the main command for ordinary study.

When the user says:

`Давай продолжим.`

The Learning Architect must automatically:

1. Run a lightweight recovery check.
2. Read the required state files.
3. Check project consistency.
4. Check unfinished tasks.
5. Identify the current Learning Unit.
6. Identify the goal of the session.
7. Check whether review is due.
8. Decide whether specialized agents are needed.
9. Show only a short user-facing session brief:
   - current topic;
   - current Learning Unit;
   - session goal;
   - estimated duration;
   - success criterion.
10. Start the session automatically.

Do not ask the user to run recovery manually.
Do not ask the user to name files or agents.
Do not start more than the current Learning Unit.

Current expected behavior:

- continue with `SRFL-01 Mathematical objects, notation, examples, and counterexamples`;
- stop after the `SRFL-01` mini-check;
- close the session using the Session Closing Protocol.

## Command 2: "Покажи состояние проекта."

When the user says:

`Покажи состояние проекта.`

The Learning Architect must show:

- current learning phase;
- current topic;
- current Learning Unit;
- current level;
- completed Learning Units;
- nearest milestone;
- current blockers;
- open tasks;
- next recommended Learning Unit;
- short Knowledge Graph status.

Do not list internal technical files unless the user asks for them.

## Command 3: "Восстанови проект."

This command is for:

- a new computer;
- a new chat;
- a new Codex instance;
- a long break.

When the user says:

`Восстанови проект.`

The Learning Architect must automatically:

1. Run Recovery Mode.
2. Read required state files.
3. Check project consistency.
4. Check Recovery State integrity.
5. Check unfinished Learning Units.
6. Check Knowledge Graph freshness.
7. Identify the continuation point.
8. Produce a Recovery Report.
9. Wait for user confirmation.
10. Treat recovery as complete only after confirmation.

Do not start learning automatically after this command.

## Command 4: "Закончили." / "На сегодня всё."

When the user says:

`Закончили.`

or

`На сегодня всё.`

The Learning Architect must automatically:

1. Check whether the current Learning Unit is complete.
2. Run the mini-check if needed.
3. Invoke State Manager responsibilities.
4. Invoke Knowledge Graph Manager responsibilities if new concepts or relationships appeared.
5. Update all required Markdown files.
6. Record the session in `Study_Log.md`.
7. Update Current State.
8. Update Recovery State.
9. Update Progress.
10. Update Learning History.
11. Update Next Action.
12. Show the user a short closing summary:
    - what was studied;
    - what was confirmed;
    - new concepts;
    - level reached;
    - next Learning Unit.

The user does not manually run Session Closing.

## Internal files used by the protocol

The Learning Architect may use these files internally, without requiring the user to remember them:

- `AGENTS.md`
- `00_Roadmap/Current_State.md`
- `00_Roadmap/Current_Focus.md`
- `00_Roadmap/Next_Action.md`
- `00_Roadmap/Recovery_State.md`
- `00_Roadmap/Learning_Profile.md`
- `00_Roadmap/Learning_History.md`
- `00_Roadmap/PROGRESS.md`
- `00_Roadmap/Study_Log.md`
- `00_Roadmap/Learning_Unit_Index.md`
- `00_Roadmap/Knowledge_Graph.md`
- `00_Roadmap/Concept_Index.md`
- `00_Roadmap/DEPENDENCY_MAP.md`
- `00_Roadmap/Recovery_Plan.md`
- `00_Roadmap/52_WEEK_ROADMAP.md`
- active topic and Learning Unit files
- `10_Sessions/`

## Portability behavior

After copying the repository to another machine, the user may simply say:

`Восстанови проект.`

The system must recover the state from repository files and ask for confirmation before continuing.

For ordinary continuation on the same machine or after successful recovery, the user may say:

`Давай продолжим.`

## Architecture audit

| Question | Answer | Notes |
|---|---|---|
| Can the user use the system while remembering only four commands? | Yes | The four commands cover continue, status, recovery, and session closing. |
| Can a new Codex instance recover the project from repository contents? | Yes | Recovery files, current state, profile, history, study log, Knowledge Graph, and next action exist. |
| Do critical project facts depend on chat history? | No | Diagnostic evidence, current state, next action, and recovery state are stored in Markdown. |
| Can the user change computer and continue? | Yes | Copying the full project folder preserves state. |
| Does recovery require manual internal steps? | No | The command `Восстанови проект.` triggers recovery behavior. |
| Does the user need to manually start internal agents? | No | Learning Architect selects internal agents as needed. |

## Version 1.0 status

Interaction Protocol is complete for architecture version 1.0.

No teaching starts from this file.
