# Agent rules index

The detailed rules that used to live in [`AGENTS.md`](../../AGENTS.md), moved word for word on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole (at most 16,000 characters). Nothing was deleted and these rules still apply. Before you change a feature, search this folder for the feature, file or function you are touching and read what it says.

## Adding a rule

Give a new rule the next free number (rule 1 if `rules/` does not exist yet), put its full text in `rules/` (ten rules per file: `001-010.md`, `011-020.md` ..., each rule headed by `<a id="rule-N"></a>` and `## Rule N: <title>`) and add its line under "Numbered rules" below, in the same pull request. Numbers never change or get reused. To change a moved section, edit its file here. Add a short line to `AGENTS.md` only when every change needs the rule; CI fails when `AGENTS.md` grows past 16,000 characters (`docs/REPOSITORY_STANDARDS.md` section 5).

## Sections still in AGENTS.md

- [Standing release rules](../../AGENTS.md#standing-release-rules)
- [Scope and baseline](../../AGENTS.md#scope-and-baseline)
- [Build and test](../../AGENTS.md#build-and-test)
- [Updates and releases](../../AGENTS.md#updates-and-releases)
- [Handoff and validation](../../AGENTS.md#handoff-and-validation)
- [Repository layout contract](../../AGENTS.md#repository-layout-contract)
- [Repository standards (all contributors and AI tools)](../../AGENTS.md#repository-standards-all-contributors-and-ai-tools)
- [Cloud agent handoffs](../../AGENTS.md#cloud-agent-handoffs)

## Numbered rules

None yet.

## Moved sections

- [Version 1.5.3 repository-move bridge](version-1-5-3-repository-move-bridge.md)
- [Version 1.5.2 rule list and preservation work](version-1-5-2-rule-list-and-preservation-work.md)
- [Version 1.5.1 unwatched protection work](version-1-5-1-unwatched-protection-work.md)
- [Version 1.5.0 protection and cleanup work](version-1-5-0-protection-and-cleanup-work.md)
- [Current deletion-option work](current-deletion-option-work.md)
- [Current compatibility and synchronization work](current-compatibility-and-synchronization-work.md)
- [Deletion feedback repair](deletion-feedback-repair.md)
- [Report-query repair](report-query-repair.md)
- [Watch-progress behavior](watch-progress-behavior.md)
