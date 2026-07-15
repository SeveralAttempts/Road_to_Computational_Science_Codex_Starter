# Reconciliation log

## 2026-07-15 initialization audit

### Inputs

- User initialization prompt.
- Repository files present at initialization.
- `source_researcher` independent audit.
- `mathematical_critic` independent audit.

### Agreements

- The official entrance-exam syllabus is absent.
- The repository was a starter shell, not yet a complete preparation system.
- Root-level `AGENTS.md` was missing despite being referenced by `README.md` and `INITIALIZE_PROMPT.txt`.
- A syllabus-to-topic mapping file is required before claiming coverage.
- The dependency map needed more explicit prerequisites.
- Completion rubrics were required before any topic could become `Exam-ready`.
- The workflow must avoid spawning every subagent by default.

### Decisions

- Created root `AGENTS.md` to define the Learning Architect, subagent policy, and reconciliation process.
- Created `SYLLABUS_MAP.md` as the future authoritative syllabus mapping file.
- Kept `TOPIC_INVENTORY.md` provisional and explicitly marked all syllabus items pending.
- Created `DIAGNOSTIC_ASSESSMENT.md`, `52_WEEK_ROADMAP.md`, `COMPLETION_RUBRICS.md`, `WORKFLOW.md`, and `SOURCE_REGISTRY.md`.
- Created top-level domain folders with README files but did not create full topic chapters or mark topics learned.
- Expanded `DEPENDENCY_MAP.md` with prerequisite edges and ownership rules.
- Strengthened `TOPIC_TEMPLATE.md` so theorem hypotheses, quantifiers, failure cases, and numerical error types are explicit.

### Unresolved

- Exact official entrance-exam syllabus.
- Institution, program, exam year, and exam format.
- Past or sample exam questions.
- Whether probability/statistics, PDE, FEM, systems, or C# are mandatory exam topics.
- Official source requirements or recommended textbooks.
