# JirehOne GitHub Defaults

This repository is the central `.github` repository for the `JirehOne` GitHub account.

## Personal Coding Policy

[AGENTS.md](AGENTS.md) is the central, version-controlled copy of the personal coding defaults adopted on December 10, 2026. It adapts Matt Pocock's approach: clarify outcomes, build small complete slices, test observable behavior, review changes, and improve the setup from actual mistakes.

For Codex, keep the personal copy at `~/.codex/AGENTS.md` in sync with this file. Project-specific instructions still apply. This repository's `AGENTS.md` is not automatically inherited by other repositories merely because it lives in the account's `.github` repository.

PAVR is on hold; publishing this policy does not resume its queue or change any service.

## Copilot Assets

- Audit skill: `.github/skills/audit/SKILL.md`

GitHub currently documents Copilot agent skills as repository-level assets under `.github/skills/`. This repository keeps the canonical copy of the audit skill so it can be installed or copied into project repositories when needed.

## Usage

Use the audit skill for evidence-first repository audits that create only:

- `docs/audits/AUDIT-<YYYY-MM-DD>.md`
- `tasks/PLAN-<YYYY-MM-DD>.md` or `docs/audits/PLAN-<YYYY-MM-DD>.md`

The audit workflow must not modify source code, stage changes, commit, push, or implement planned tasks.

