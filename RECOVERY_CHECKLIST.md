# Recovery checklist

Use this checklist to verify that the project can move to another machine or a new Codex thread.

## Manual portability check

1. Copy or clone the full project folder.
2. Open the project root in Codex.
3. Confirm that `AGENTS.md` exists.
4. Confirm that `RECOVERY_PROMPT.txt` exists.
5. Confirm that these state files exist:
   - `00_Roadmap/Recovery_State.md`
   - `00_Roadmap/Current_State.md`
   - `00_Roadmap/Current_Focus.md`
   - `00_Roadmap/Next_Action.md`
   - `00_Roadmap/Learning_Profile.md`
   - `00_Roadmap/Learning_History.md`
   - `00_Roadmap/PROGRESS.md`
   - `00_Roadmap/Study_Log.md`
   - `00_Roadmap/Knowledge_Graph.md`
   - `00_Roadmap/Concept_Index.md`
   - `00_Roadmap/Learning_Unit_Index.md`
6. Confirm that `00_Roadmap/Study_Log.md` points to the latest session file, if any.
7. Confirm that `00_Roadmap/Current_State.md`, `Current_Focus.md`, and `Next_Action.md` agree on the active Learning Unit.
8. Confirm that the active Learning Unit appears in `00_Roadmap/Learning_Unit_Index.md`.
9. Confirm that the active Learning Unit is not blocked by `00_Roadmap/DEPENDENCY_MAP.md`.
10. Confirm that the current topic path exists.
11. Paste the contents of `RECOVERY_PROMPT.txt` into the new Codex thread.
12. Wait for a recovery report.
13. Continue only after confirming the recovered state.

## Interaction Protocol check

After recovery succeeds, the user should be able to use only:

- `Давай продолжим.`
- `Покажи состояние проекта.`
- `Восстанови проект.`
- `Закончили.`

No manual invocation of internal agents should be required.

## Current expected recovery result

- Current large topic: `Sets_Relations_Functions_Logic`
- Current Learning Unit: `SRFL-01`
- Status: Not started
- Level: 0
- Next action: confirm architecture, then begin only `SRFL-01`

## Failure conditions

Recovery is not complete if:

- the active Learning Unit cannot be identified;
- the next action cannot be identified;
- diagnostic baseline is missing;
- progress/status conflicts with current state;
- latest completed session is not indexed;
- roadmap and recovery plan contradict each other;
- continuation depends on chat history.
