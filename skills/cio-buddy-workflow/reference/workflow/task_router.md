# Task Router

| Request pattern | Mode | Required input | Output | Gate |
|---|---|---|---|---|
| Fix wording, typo, format, link, metadata | QUICK EDIT | Existing artifact | Revised artifact + quick check | Only if meaning/status changes |
| Regenerate or polish HTML handoff from approved Markdown | QUICK EDIT | Approved Markdown/package | Content-only HTML handoff + parity check | No content gate unless source changes |
| Audit/check transcript before production | ASSET BUILD | Transcript + session name | Transcript audit report in `runs/[session]/01-audit/audit-report.md` + checkpoint | Transcript Audit Gate |
| Create one quiz/matching/checklist/video script | ASSET BUILD | Source + topic/objective | One Markdown asset + QA report; if source is transcript, run Transcript Audit Gate first | If meaning, realism, or answer key uncertain |
| Turn source into one lesson | LESSON PACKAGE | Source + audience/context | Content plan, Markdown asset, QA, revised Markdown, mandatory HTML handoff; if source is transcript, run Transcript Audit Gate first | Compact plan gate if structure/format new |
| Design course/module/lesson/unit structure | MODULE DESIGN | Course goal/source set | Cut modules via `evals/module_split_eval.md` (break script dài → nhiều module nhỏ follow được; 4–6/course, split course if >6) → cut lessons (1 key message) → plan units (≥2: dạy+củng cố, có format) → content plan + gate questions; if source is transcript, run Transcript Audit Gate first | Learning Design Gate (SME gate at module cut, lesson cut, unit breakdown) |
| Make ready to publish | PUBLISH READY | Latest Markdown artifact + source + decisions | Full QA on Markdown, issue log, Markdown package, content-only HTML handoff, final status; if source is transcript, verify Transcript Audit Gate first | Final Publish Gate |

Controller must choose the smallest safe mode.

## Transcript source rule

For any transcript-based task in `ASSET BUILD`, `LESSON PACKAGE`, `MODULE DESIGN`, or `PUBLISH READY`, run Bước 1 — Transcript Audit before Source Packet or production.

Required resources:

- `workflow/resources/script-structure-and-audit.md`
- `workflow/resources/brand-guideline-v2.md`
- `workflow/templates/transcript_audit_report.md`

Transcript Audit output:

- Audit report: `runs/[session]/01-audit/audit-report.md`
- Working copy after approval only: `runs/[session]/01-audit/working-transcript.md`
- Decision log: `runs/[session]/session-log.md`, section `## Bước 1`

Do not edit source files under `transcripts/`. Do not create or modify a working transcript until the user approves which audit fixes to apply.

## HTML handoff rule

HTML handoff is mandatory for lesson/package outputs, but it is not a learning format and is not produced during Phase 5 Production.

- Phase 5 outputs Markdown only.
- QA reviews Markdown as the source of truth.
- Phase 8 builds HTML from approved/revised Markdown.
- HTML must contain content only for content audit and dev parsing.
- Do not render QA reports, issue logs, reviewer comments, internal assumption logs, approval discussion, or blocker/major/minor notes inside HTML.
