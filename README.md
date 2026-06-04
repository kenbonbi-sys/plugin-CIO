# CIO Academy — Claude Code plugin

A Claude Code plugin that bundles the MoMo **CIO Academy** learning-content toolkit as three
first-class skills.

## What's inside

| Skill | Purpose |
|---|---|
| **elearning-course-designer** | E-learning scripting for CIO Academy: bite-sized video scripts, 2-column Audio/Visual storyboards, Bloom's objectives, microlearning structure, interactive pauses, gamification (Gen Z internal audience). |
| **market-research-expert** | Market research end-to-end: desk / qualitative / quantitative methods, fintech + automotive benchmarks, insight synthesis, Google Slides / PowerPoint report templates, pre-PRD checklist. |
| **cio-buddy-workflow** | The "Workflow V2" operating brain: triage a request, choose a run mode, gate transcripts, build a Content Plan, run a 3-lens QA, and package output to publish-ready. Carries the router, 5 roles, policies, templates, and evals as on-demand `reference/` files. |

The three skills are designed to work together: research with **market-research-expert** → design the
asset with **elearning-course-designer** → route, gate, QA, and package it with **cio-buddy-workflow**.

## Layout

```text
cio-academy-plugin/
  .claude-plugin/plugin.json
  README.md
  skills/
    elearning-course-designer/SKILL.md
    market-research-expert/SKILL.md
    cio-buddy-workflow/
      SKILL.md
      reference/                 # Workflow V2 source-of-truth (read on demand)
        WORKFLOW_FULL_GUIDE_VI.md
        workflow/  (router, controller, policies, templates, evals, resources)
        roles/     (controller, producer, reviewer, assembler, sme_user)
```

Skills are auto-discovered from `skills/` — no extra registration is needed once the plugin is installed.

## Installing it locally

This folder ships its own marketplace manifest (`.claude-plugin/marketplace.json`, marketplace name
`momo-cio-academy`), so you can register it and install in two commands:

```text
/plugin marketplace add C:\Users\khang.pham2\Desktop\cio-academy-plugin
/plugin install cio-academy@momo-cio-academy
```

After install, run `/help` or open the skills list and confirm the three skills appear.

**From the zip:** unzip `cio-academy-plugin.zip` anywhere, then run the same two commands pointing at
the unzipped folder.

**For a team:** push this folder to a git repo and `/plugin marketplace add <repo-url>` instead of a
local path — everyone then installs with `/plugin install cio-academy@momo-cio-academy`.

## Not included (by design)

- The source workflow folder's `runs/`, `outputs/`, and `display/` directories (historical run
  records and produced artifacts — not operating logic).
- The unrelated `learning-course-designer` skill (a generic teaching/"explain mode" skill, separate
  from this CIO Academy toolkit).

## Versioning

Edit `.claude-plugin/plugin.json` to bump `version`, adjust `author`, or change `keywords`.
