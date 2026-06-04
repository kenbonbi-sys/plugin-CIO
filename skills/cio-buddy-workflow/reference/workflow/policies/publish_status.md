# Publish Status Policy

| Status | Use when |
|---|---|
| DRAFT | Artifact is being produced |
| REVIEW_READY | Artifact is ready for QA/review |
| REVISION_REQUIRED | QA or SME/user requested changes |
| READY_FOR_SME_FINAL_APPROVAL | Markdown package and content-only HTML handoff are assembled and waiting final approval |
| READY_FOR_PUBLISH | Full QA passed and SME/user approved final |
| BLOCKED_BY_QA | Blocker/major issue remains |
| BLOCKED_BY_SME_CONFIRMATION | SME/user decision is needed |

`READY_FOR_PUBLISH` requires source packet, QA report with 3 lenses on the Markdown source, resolved/accepted blocker/major issues, Markdown-to-HTML content parity, content-only HTML handoff with no QA/internal logs rendered inside it, and explicit SME/user final approval.
