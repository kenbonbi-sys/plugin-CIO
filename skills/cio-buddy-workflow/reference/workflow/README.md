# Workflow V2 Folder

This folder contains the active Workflow V2 operating system.

## Start here

| Purpose | File |
|---|---|
| Source of truth | [WORKFLOW_V2_SIMPLIFIED.md](WORKFLOW_V2_SIMPLIFIED.md) |
| Controller | [controller.md](controller.md) |
| Task router | [task_router.md](task_router.md) |
| Policies | [policies/](policies/) |
| Resources | [resources/](resources/) |
| Templates | [templates/](templates/) |
| Evals | [evals/](evals/) |

## Active model

Workflow V2 uses roles and run modes:

- Controller
- Producer
- Reviewer
- Assembler
- SME/User

Run modes:

- QUICK EDIT
- ASSET BUILD
- LESSON PACKAGE
- MODULE DESIGN
- PUBLISH READY

## Transcript-based work

Any task that starts from a transcript must run Bước 1 — Transcript Audit before Source Packet, Content Plan, script writing, or production.

Required files:

- [resources/script-structure-and-audit.md](resources/script-structure-and-audit.md)
- [resources/brand-guideline-v2.md](resources/brand-guideline-v2.md)
- [templates/transcript_audit_report.md](templates/transcript_audit_report.md)

Outputs live under `runs/[session]/01-audit/`. Never edit source files under `transcripts/`; apply approved fixes only to `working-transcript.md`.

## HTML handoff

Phase 5 Production outputs Markdown only. QA reviews the Markdown source of truth.

Every lesson/package output must then go through Phase 8 — Markdown Package + HTML Handoff. The HTML handoff is mandatory, content-only, and built from approved/revised Markdown for content audit and dev parsing. Do not render QA reports, issue logs, reviewer comments, internal assumption logs, approval discussion, or blocker/major/minor notes inside HTML.
