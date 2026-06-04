---
name: cio-buddy-workflow
description: >
  Quy trình điều phối sản xuất nội dung học tập nội bộ CIO Academy (MoMo) theo hệ "CIO Buddy
  Workflow V2". Kích hoạt khi người dùng muốn lập kế hoạch, route, gate, QA hoặc đóng gói một
  asset/lesson/module học tập end-to-end — không chỉ viết content mà còn quyết định run mode, kiểm
  tra transcript, lên Content Plan, chạy QA 3 lens, và đưa ra HTML handoff. Dùng skill này khi gặp:
  "workflow", "quy trình sản xuất nội dung", "run mode", "QUICK EDIT", "ASSET BUILD",
  "LESSON PACKAGE", "MODULE DESIGN", "PUBLISH READY", "content plan", "source packet",
  "transcript audit", "QA report", "issue log", "HTML handoff", "publish", "Course/Module/Lesson/Unit",
  "cắt module", "CIO Buddy". English triggers: orchestrate/plan/route/QA/package internal learning
  content, choose a run mode, audit a transcript, build a content plan, run a 3-lens QA, or take an
  asset to publish-ready. Pairs with the elearning-course-designer and market-research-expert skills.
---

# CIO Buddy Workflow V2 — Orchestrator

This skill is the **operating brain** for producing internal learning content at CIO Academy (MoMo).
It does not write the content itself — it decides *how a request should be run*: which run mode,
which gates, what artifacts, and when something is safe to publish. The full source-of-truth lives
in the `reference/` files bundled with this skill; read them on demand (paths below).

## When to use this skill (and how it pairs with the others)

Use **cio-buddy-workflow** to triage and route a learning-content request, manage gates/QA/status,
and package the output. It works together with two sibling skills in this plugin:

- **`market-research-expert`** — gather/cross-check data and produce research insight (desk / qual /
  quant) when a lesson needs grounded market or user context.
- **`elearning-course-designer`** — script and storyboard a video or learning asset (HSDEC hook,
  2-column Audio/Visual, Bloom's objectives, interactive pauses, gamification).

Typical flow: research with `market-research-expert` → design the asset with
`elearning-course-designer` → **route, gate, QA, and package** with this skill.

## Content taxonomy (Phương án A)

```text
Course  ->  Module  ->  Lesson  ->  Unit
```

- **Course** — container; hard cap **4–6 modules/course**. Number of courses is not fixed: a theme
  line (Quali · Quanti · Desk) splits into a new course (Quanti, Quanti 2, …) when modules exceed 6.
- **Module** — 4–6 per course; cut from a long script (see `reference/workflow/evals/module_split_eval.md`).
- **Lesson** — carries **exactly 1 learning objective**.
- **Unit** — delivery block where **format is chosen**; no objective of its own. Each lesson has
  **≥2 units** (1 introductory/teach + 1 reinforce). Bloom's level and format are two separate axes.

## Run modes — pick the smallest safe mode

| Mode | Use when | Default flow |
|---|---|---|
| **QUICK EDIT** | Wording, typo, format, link, metadata, or regenerate/polish HTML handoff | Intake → Edit → Quick Check → Done |
| **ASSET BUILD** | One learning asset from a clear source | Intake → (Transcript Audit Gate if transcript) → Source Packet → Markdown Asset → QA → Revise |
| **LESSON PACKAGE** | One lesson/package from a clear source | + Content Plan → Produce Markdown → QA → Revise → HTML Handoff |
| **MODULE DESIGN** | Design/restructure course/module/lesson/unit | Transcript Cleaning → Source Packet → cut Module → cut Lesson → plan Units → Content Plan → Learning Design Gate → Sample |
| **PUBLISH READY** | Final / high-risk / batch publish | Full 3-lens QA → Issue Log → Revise → Final QA → Markdown Package + HTML Handoff → SME Final Gate |

Escalate to a heavier mode when the task touches professional meaning, course/module/lesson
structure, unit breakdown, course split (>6 modules), the learning objective, an answer key/scoring,
scenario realism/internal process, or final publish status. Full router:
`reference/workflow/task_router.md`.

## Standard pipeline (linear, conditional)

```text
Intake
  -> Transcript Audit Gate     (if the source is a transcript — STOP at CHECKPOINT 1)
  -> Source Packet + Assumption Log
  -> Content Plan              (structure + objective + unit/format decision)
  -> Production                (Markdown content artifact ONLY)
  -> QA Report                 (3 lenses)
  -> Revision
  -> Markdown Package + HTML Handoff   (HTML is content-only, mandatory at the end of a lesson/package)
  -> SME Final Approval        (if publishing)
```

No stage is mandatory for every task — the run mode decides which stages run. HTML is **not** a
learning format: Phase 5 produces Markdown only; Phase 8 builds content-only HTML from
approved/revised Markdown and never includes QA reports, issue logs, reviewer comments, or internal
assumption/approval notes.

## Roles (role-based, not agent-heavy)

| Role | Does | Must not |
|---|---|---|
| **Controller** | Triage, choose run mode, manage gates/status/source/assumption/issue logs | Write content, self-approve publish |
| **Producer** | Content plan, choose format, write/revise Markdown asset | Self-QA, build HTML in Phase 5, mark final |
| **Reviewer** | QA via 3 lenses (source grounding, learning design, learner experience) | Rewrite the artifact directly |
| **Assembler** | Package Markdown + build content-only HTML handoff | Change objective/answer key, drop unresolved issues |
| **SME/User** | Confirm meaning, structure, answer keys, final publish | — |

## QA = 3 lenses, and status labels

- **Lens 1 Source Grounding** · **Lens 2 Learning Design** · **Lens 3 Learner Experience**.
  Severity: Blocker / Major / Minor. Reviewer logs issues, never rewrites.
- Status: `DRAFT` → `REVIEW_READY` → `REVISION_REQUIRED` → `READY_FOR_SME_FINAL_APPROVAL` →
  `READY_FOR_PUBLISH` (only after full QA + explicit SME/user final approval), plus `BLOCKED_BY_QA`
  / `BLOCKED_BY_SME_CONFIRMATION`.

## Transcript safety

Any task starting from a transcript must run the **Transcript Audit Gate** first: read
`reference/workflow/resources/script-structure-and-audit.md` and
`reference/workflow/resources/brand-guideline-v2.md`, produce a 4-part audit report using
`reference/workflow/templates/transcript_audit_report.md`, then **stop and wait for user
confirmation** before any rewrite or working copy. Never edit the original transcript.

## Reference index (read on demand)

- **Source of truth:** `reference/workflow/WORKFLOW_V2_SIMPLIFIED.md`
- **Router:** `reference/workflow/task_router.md` · **Controller:** `reference/workflow/controller.md`
- **Roles:** `reference/roles/INDEX.md` (controller / producer / reviewer / assembler / sme_user)
- **Policies:** `reference/workflow/policies/` (source_grounding, learning_design, learner_experience, publish_status)
- **Templates:** `reference/workflow/templates/` (source_packet, content_plan, qa_report, issue_log, package_handoff, transcript_audit_report)
- **Evals/checklists:** `reference/workflow/evals/` (module_split_eval, structure_scorecard, quick_checklist, publish_checklist, router_tests)
- **Resources:** `reference/workflow/resources/` (transcript-cleaning, script-structure-and-audit, brand-guideline-v2)
- **Full walkthrough (VI):** `reference/WORKFLOW_FULL_GUIDE_VI.md`

## Practical default for a new request

1. Triage and pick the smallest safe run mode (`reference/workflow/task_router.md`).
2. If the source is a transcript → run the Transcript Audit Gate and stop at CHECKPOINT 1.
3. Small task → QUICK EDIT or ASSET BUILD. New structure → Content Plan, stop at the Learning Design Gate.
4. Produce **Markdown only**; QA on the Markdown; build content-only HTML in Phase 8.
5. Final/publish → run PUBLISH READY fully; only mark `READY_FOR_PUBLISH` with explicit SME/user approval.
