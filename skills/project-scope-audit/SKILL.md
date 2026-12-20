---
name: project-scope-audit
description: Audit and simplify over-specified software projects. Reduce scope to confirmed outcomes and essential constraints, consolidate redundant agent-facing Markdown into the new-project-harness files, and remove unnecessary comments without changing application behavior. Use for project cleanup, specification creep, bloated backlogs, or agent-generated documentation.
---

# Project scope audit

Leave the project easier to understand, change, and verify. Specify what the user needs, not every step an agent might take. Delete before rewriting. Prefer code, tests, and configuration over redundant prose.

This is the maintenance counterpart to `new-project-harness`, not another planning framework.

## 1. Inspect before editing

Default to audit and reversible, evidence-backed cleanup. If asked for an audit or plan only, do not edit.

Confirm the repository root and scope. Review Git status, diffs, and recent history. Read applicable agent instructions, harness files, README, specifications, manifests, CI, relevant implementation, and tests. Use user requests, seed documents, linked issues, and history to distinguish actual decisions from agent proposals.

Inventory project-owned Markdown, backlog entries, and comments. Exclude dependencies, generated files, vendor code, submodules, caches, and secrets. Search for references to candidate files in code, configuration, CI, documentation, tests, and prompt loaders.

Identify existing verification commands. Run relevant non-destructive checks before editing when feasible. Do not install dependencies, run migrations, start services, or execute side-effecting initialization merely to audit.

Preserve unrelated changes and untracked user files. Do not delete files without a reliable recovery path. Do not reset, stash, or clean the repository without permission. Respect repository instructions.

## 2. Recover the core tenets

Identify the smallest truthful specification:

- **Purpose:** who uses the project, the problem it solves, and the intended result.
- **Features:** confirmed, independently verifiable user outcomes.
- **Constraints:** actual non-goals, compatibility, security, privacy, operational needs, and other consequential commitments.
- **State:** what works, what remains unfinished, and the next concrete action.

User decisions establish intended scope. Code and tests establish current behavior, not necessarily intended scope. A feature is not required merely because an agent proposed it, nor dispensable because it is unfinished.

For each requirement, ask what evidence supports it, whether it describes an outcome or implementation detail, and whether another source already expresses it.

Remove duplicated requirements, unapproved speculative features, premature architectural commitments, unnecessary implementation checklists, hypothetical edge-case policies, and generic ceremonies. Preserve confirmed outcomes and real constraints. Do not invent priorities or acceptance criteria.

If intent is genuinely ambiguous, preserve the item pending a decision. Ask once about consequential scope changes rather than silently choosing a different product. Do not ask about routine reversible cleanup that repository evidence supports.

## 3. Consolidate into the existing harness

Follow `new-project-harness` (read the installed skill when available). Keep its five concerns separate:

| File | What belongs here |
|---|---|
| `AGENTS.md` | Brief purpose, essential constraints and non-goals, working rules, startup and verification path, definition of done. |
| `feature-list.json` | Confirmed outcomes, feature IDs, dependencies, status and actual verification evidence. |
| `init.sh` | Reproducible setup and verification. Preserve executable behavior. |
| `progress.md` | Current durable state, relevant decisions, blockers and next priority. |
| `session-handoff.md` | Immediate next-session context and actions. |

Keep the harness preferences for mise where applicable, ASD-STE100 Simplified Technical English, one active feature, verification, Git and continuity.

In the feature list, preserve its schema and useful IDs. Merge implementation subtasks into their parent outcome when appropriate. Repair dependency references and preserve their meaning. Retain unfinished confirmed outcomes. Do not discard relevant evidence, inflate completion status, or introduce dependency cycles. Keep at most one feature in progress; report status conflicts that evidence cannot resolve.

Keep progress and handoff focused on current work. Preserve unique relevant decision history and evidence without repeating the project specification. Use existing Git history rather than creating an archive.

Create missing harness files only when needed to preserve a real concern and authorized, not simply to populate a template.

## 4. Prune Markdown outside the harness

Classify each file by function, not name:

- **Consolidate and delete:** redundant agent specifications, product or architecture proposals, plans, task lists, roadmaps, generated reports and duplicate state files. Transfer only unique confirmed requirements, constraints or current state to the proper harness file. Verify the transfer and resolve references before deletion.
- **Delete:** stale agent artifacts that contain no unique required information and have no consumers.
- **Keep narrowly:** human-facing README (purpose, installation, usage), licenses, attribution, required policies, public API/protocol contracts, essential deployment and recovery instructions, user-authored source material, and required documentation. Preserve nested agent instructions with distinct local rules. Use links rather than copying these documents into the harness.
- **Keep pending decision:** conflicting requirements, ambiguous ownership, authoritative user-authored specifications, and documents whose removal would destroy unique information or break a workflow.

Markdown can be executable examples, runtime prompts, fixtures, documentation generator inputs, or product content. Treat those as functional assets, not disposable prose.

Do not create replacement specifications, archive folders, stub files, new planning systems, or a permanent audit report. The objective is one canonical location per agent-facing concern, not a specific file or line count.

## 5. Remove unnecessary comments

Review each comment in context using language-aware edits. Never perform blanket regex stripping.

Remove narration of obvious code, decorative banners, filler, duplicate explanations, obsolete TODOs, commented-out code, and private docstrings that merely restate the implementation and have no runtime or tooling function.

Keep or shorten legal notices, public API contracts, non-obvious invariants, safety/security rationale, external protocol constraints, vendor quirks, and useful TODOs that identify unresolved work. Preserve shebangs, encoding declarations, build tags, executable docstrings, compiler/linter/type-checker/formatter/test/coverage/generator directives, and other semantically significant comments.

Investigate comments such as "do not remove" using surrounding code, tests and history. If they describe a genuine constraint, retain the essential rationale. If making the code self-explanatory or enforcing a constraint requires a refactor, report the smallest follow-up rather than changing executable behavior during this audit. Do not remove suppressions simply because they are comments.

## 6. Verify and finish

Apply safe changes in a focused diff. Preserve established behavior, data, public contracts, security controls, and user work. Do not implement features, delete functionality, refactor application code, or change tooling under the guise of cleanup.

As required by the harness, ask before materially rewriting or removing existing instructions, confirmed scope, or project state unless the user has already approved those changes. Present the proposed core tenets and affected files in one decision request. Continue independent, safe cleanup while leaving ambiguous changes pending.

Verify:

- Compare the reduced harness against confirmed requirements and constraints. Check that unique information survived and no new requirements appeared.
- Parse the feature tracker; check IDs, dependencies, status and evidence. Check references and run `bash -n init.sh` if present.
- Inspect every deletion and modified comment. Preserve executable code, configuration values, directives, runtime strings and tests. Resolve broken references.
- Rerun applicable existing non-destructive checks and compare with baseline. Restore cleanup that causes regressions without reverting unrelated user work. Report unrun checks honestly.
- Inspect Git diff and status. Follow the project's verified-work commit policy. Never commit unrelated, failed, incomplete or untested work. Leave the diff uncommitted if the user requested review first.

Return a concise chat summary: retained core tenets, files consolidated or deleted, exceptions and comment cleanup, unresolved decisions or follow-ups, verification and commit status. Do not write another Markdown report.

If the project is already lean, say so and stop.

Inspired by [pstack](https://github.com/ahmedbenaw/pstack)'s subtraction, reader-load, evidence, prose and comment-review principles. Uses [new-project-harness](../new-project-harness/SKILL.md) conventions. No external skills or subagent extensions required.
