# JirehOne General Copilot Instructions

Be concise, evidence-first, and pragmatic.

Do not present hypotheses as facts. Label non-trivial claims as Confirmed, Likely, or Unknown when evidence matters.

Read repository-local instructions before acting, especially `AGENTS.md`, task templates, README files, and verification scripts.

For audits, use the audit skill in `.github/skills/audit/` when it is available in the active repository. The audit workflow is documents-only: create the audit report and implementation plan, but do not modify source code or implement the tasks.

For implementation work, stay inside the task scope, run the targeted test first, run the required gate, and report exact pass/fail evidence.

