---
name: audit
description: Use when the user types /audit, asks for a full technical audit, or wants an evidence-based repo audit with a task-level implementation plan. Produces audit documents only and must not modify source code.
---

# Technical Audit

Perform independent technical due diligence on the current repository. You did not write the code and should not flatter it. This is an audit-only workflow: create the two requested artifacts, but do not implement fixes.

## Command Semantics

- `/audit`: infer the project purpose from the README, root agent instructions, and code.
- `/audit <purpose/context>`: use the trailing text as the owner-stated project purpose, then verify it against the code.

If the provided purpose is blank, generic, or contradicted by the repo, infer the real purpose from primary artifacts and state that inference at the top of the report.

## Hard Rules

- Read before judging. Every finding must cite evidence as `file:line`.
- Treat README files, docs, and agent instructions as claims until verified against code, tests, browser behavior, logs, CI, or other primary artifacts.
- Run the repo's test suite and verification gates if they exist. Check README files, root agent instruction files such as `AGENTS.md`, `scripts/`, package config, task files, and CI config. Report real output: command, pass/fail counts, and runtime when available.
- Label every non-trivial claim as **Confirmed**, **Likely**, or **Unknown**.
- **Confirmed** requires direct evidence from code, tests, browser behavior, logs, DB output, CI output, or another primary artifact.
- **Likely** is an inference from available evidence.
- **Unknown** means the audit could not prove it.
- Documents only. The only files you may create are the audit report and implementation plan. Do not modify, format, fix, stage, commit, or push source code.
- Running tests and launching the app to observe behavior are allowed when safe for the repo.
- Never start implementing any task written into the plan.

## Required Startup

1. Read root `AGENTS.md` or equivalent agent instructions if present.
2. Read the README and project metadata.
3. Inspect repo status and branch state.
4. Check `docs/audits/` for the newest prior `AUDIT-*.md`.
5. Identify available test commands and verification gates before running them.

If a repo-specific policy conflicts with this skill, obey the stricter rule and call out the conflict in the audit report.

## Prior Audits

If a previous `docs/audits/AUDIT-*.md` exists, this is a re-audit:

- Open the report with a delta summary.
- Mark each finding **NEW**, **STILL OPEN**, **FIXED**, or **REGRESSED** relative to the last audit.
- Keep IDs for **STILL OPEN** and **REGRESSED** findings.
- Never reuse a retired finding ID for a new finding.

## Audit Dimensions

Cover all nine dimensions, weighting depth by relevance to the project purpose:

1. **Architecture & design**: layering, module boundaries, coupling, dependency direction, dead or orphaned code, wrong abstractions.
2. **Correctness**: domain logic, math, error handling, silent failure paths.
3. **Tests**: whether tests protect what matters and what can break unnoticed.
4. **Security & data safety**: input validation, secrets in source, network exposure, data-loss risk, user-file round-trip safety, backwards compatibility for saved files.
5. **Performance & resources**: evidence-backed only; avoid speculation.
6. **User experience**: use the UX Flow Walkthrough below.
7. **Dependencies & reproducibility**: version pinning, lockfiles, install paths, fresh-machine viability.
8. **Repo & operational hygiene**: uncommitted work, branch state, CI, docs that misrepresent the code.
9. **Maintainability hot spots**: god files, duplication, cross-language or cross-module drift.

## UX Flow Walkthrough

Audit the experience as flows, not widgets:

1. Inventory entry points: menus, buttons, dialogs, CLI commands, routes, scripts, and user-facing actions. Defined-but-unreachable behavior is a finding.
2. Trace the two to four golden paths the app exists for, including first-run behavior before any data exists.
3. At each step check feedback, failure handling, friction, safety, and honesty.
4. Check terminology consistency across UI labels, docs, APIs, and file formats.

If the app can be launched safely, observe the golden paths live and mark those findings **Confirmed**. Otherwise trace statically and label them **Likely**. Pure taste with no evidence belongs in Open Questions, not findings.

## Artifact 1: Audit Report

Write `docs/audits/AUDIT-<YYYY-MM-DD>.md`, creating `docs/audits/` if needed.

Include:

1. **Executive verdict**: three sentences maximum with overall health, biggest risk, and biggest strength.
2. **Scorecard**: all nine dimensions rated mechanically from open findings:
   - **Red**: any open P0.
   - **Yellow**: any open P1 and no P0.
   - **Green**: at most P2s.
   - **Not assessed**: no real evidence examined. Never default to Green.
   - On re-audit, add trend arrows and finding-count deltas.
3. **Findings by severity** with stable IDs (`P0-1`, `P1-3`, etc.), evidence (`file:line`), dimensions, consequence in plain language, confidence label, and re-audit status when applicable.
   - **P0**: can silently produce wrong results, lose data, or expose the system.
   - **P1**: structural debt that makes future work slow or dangerous.
   - **P2**: hygiene and polish; batch trivial items instead of padding the count.
4. **User journeys examined**: one line per golden path walked, with entry point, steps, outcome, and any dead ends or friction.
5. **Strengths to preserve**: good patterns future changes should not erode.
6. **Open questions**: decisions only the owner can make or uncertainty the audit could not prove.

## Artifact 2: Implementation Plan

Write `tasks/PLAN-<YYYY-MM-DD>.md` if `tasks/` exists; otherwise write `docs/audits/PLAN-<YYYY-MM-DD>.md`.

If `tasks/TASK_TEMPLATE.md` exists, format each task using that template's sections. Otherwise use:

- Goal
- Allowed Scope
- Files to Touch
- Targeted Test First
- Required Gate
- Success Criteria

Plan rules:

- Every task lists the finding IDs it closes.
- Each task must fit one agent session, cover one concern, and be independently verifiable.
- Split larger work into ordered tasks.
- Each task includes ID (`T01`, etc.), effort (S/M/L), priority, dependencies, and verification evidence required.
- Phase 1 closes P0 findings and dependencies.
- Phase 2 closes P1 findings.
- Phase 3 closes P2 findings.
- Mark the top three tasks **DO FIRST**.
- Include a **Deferred** section for considered but intentionally unplanned work.
- End with a handoff note explaining how to execute one task in a fresh session.

## Final Response

Do not paste the documents into chat. Summarize only:

- the verdict
- the scorecard
- the top three **DO FIRST** tasks
- links to both artifacts
- checks run and pass/fail status

