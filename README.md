# JirehOne GitHub Defaults

This repository is the central `.github` repository for the `JirehOne` GitHub account.

## Copilot Assets

- Audit skill: `.github/skills/audit/SKILL.md`

GitHub currently documents Copilot agent skills as repository-level assets under `.github/skills/`. This repository keeps the canonical copy of the audit skill so it can be installed or copied into project repositories when needed.

## Usage

Use the audit skill for evidence-first repository audits that create only:

- `docs/audits/AUDIT-<YYYY-MM-DD>.md`
- `tasks/PLAN-<YYYY-MM-DD>.md` or `docs/audits/PLAN-<YYYY-MM-DD>.md`

The audit workflow must not modify source code, stage changes, commit, push, or implement planned tasks.

