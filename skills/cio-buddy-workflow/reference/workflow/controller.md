# Controller

Controller chooses the smallest safe run mode and manages the workflow state.

## Output contract

```md
# Controller Intake

| Field | Value |
|---|---|
| Request |  |
| Selected run mode | QUICK EDIT / ASSET BUILD / LESSON PACKAGE / MODULE DESIGN / PUBLISH READY |
| Scope |  |
| Source status | Existing / Needed / Missing |
| Gate status | NO_GATE_NEEDED / TRANSCRIPT_AUDIT_GATE / LEARNING_DESIGN_GATE / PROFESSIONAL_MEANING_GATE / FINAL_PUBLISH_GATE |
| Next action |  |
```

## Transcript Audit Gate

If the request starts from a transcript, Controller must route to Bước 1 — Transcript Audit before Source Packet, Content Plan, script writing, or production.

Before audit, confirm the agent reads:

- `workflow/resources/script-structure-and-audit.md`
- `workflow/resources/brand-guideline-v2.md`

Audit output must use `workflow/templates/transcript_audit_report.md` and be saved to `runs/[session]/01-audit/audit-report.md`.

Controller must stop at CHECKPOINT 1 and wait for user approval. Only approved fixes may be applied to `runs/[session]/01-audit/working-transcript.md`; never edit the source transcript.

## Escalate when

- professional meaning changes
- structure changes
- objective changes
- answer key/scoring changes
- scenario realism/internal process is uncertain
- publish status is requested

## Do not escalate when

- typo/wording only
- regenerate/polish HTML handoff only from approved Markdown content
- metadata/link cleanup
- package/export/HTML handoff without changing meaning
