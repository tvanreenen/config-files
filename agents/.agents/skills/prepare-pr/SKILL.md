---
name: prepare-pr
description: Draft or revise PR titles and descriptions from branch, repository, and task context. Use when writing, reviewing, improving, or publishing PR copy on any Git host. Create or update a hosted PR only when explicitly requested and after confirming GitHub hosting.
---

# Prepare PR

Write a **context rich, reader accessible, reviewer friendly** PR description.

Write for readers who may be unfamiliar with the project or task. Explain the affected part of the system, its purpose, and any domain terms needed to follow the change. Default to a substantive explanation that supports review now and understanding later. Make its depth accessible through clear organization and prose. Preserve useful context, examples, and technical explanation while removing repetition and filler.

## Understand the change

- Use the requested base branch, the existing PR's base, or an inferred base from Git metadata, in that order.
- Inspect the complete committed diff against the merge base. Distinguish uncommitted changes from the PR scope.
- Establish motivation, constraints, and decisions from repository and task context; use commit messages as supporting evidence. Ground claims in inspected evidence and state material uncertainty.
- When revising a PR, read its current title and description alongside the final diff. Preserve relevant context and incorporate corrections established during the task.

## Write the title

Name the primary outcome with a concrete verb and specific wording. Use a sentence-style subject line without conventional commit prefixes, bracketed tags, or a trailing period unless repository conventions require them.

## Develop the description

### Build the explanation

Organize around the questions a reviewer needs answered. Open with the problem and resulting behavior, then explain the solution and its reasoning. Develop these areas where relevant:

- **Context:** The affected system, previous behavior, consequences, and what prompted the work. Use concrete scenarios or before-and-after examples when helpful.
- **Change:** What users, callers, or maintainers can expect, including boundaries, edge cases, compatibility, and supporting changes.
- **Reasoning:** How the solution works, why it fits the system, and consequential constraints, tradeoffs, or alternatives.
- **Deployment and operations:** Explain how the change reaches production and what operators need to know. Cover relevant prerequisites, deployment order, configuration or schema changes, compatibility during rollout, monitoring, and rollback constraints. Identify material risks and follow-up work, grounding deployment guidance in the repository's actual mechanisms.
- **Verification:** Checks performed, their results, what they establish, and what remains unverified.

Choose headings and an order that fit the change. Explain technical details through their purpose and group related changes by behavior or responsibility. Give subtle decisions enough explanation even when the code change is small.

Describe the final implementation. Rewrite the title and description when scope changes, disclose ancillary or unrelated work, and include history only when it explains a relevant decision.

### Show the distribution of work

When useful, place a line count table after the opening overview. Derive additions and deletions from the committed PR diff, group them by meaningful component or area, and include a total row. Separate tests, documentation, generated output, or mechanical changes where that reveals the balance of work. Avoid reproducing the file list.

### Present it clearly

Use connected paragraphs to develop explanations, lists for parallel facts or steps, and tables for comparisons. Omit empty boilerplate.

Link selectively to relevant repository code, tests, related issues or PRs, and external documentation when they help readers understand a decision, inspect supporting evidence, or carry out an operational step. Place links where they support the explanation and use revision-specific code links when the exact version matters.

Keep each Markdown paragraph on one logical line. On GitHub, reserve `#1`, `#2`, and similar notation for intentional issue or PR references.

## Publish only when requested

Create or update a hosted PR only when explicitly requested.

- Confirm the host from `origin`. For GitHub or GitHub Enterprise, verify the repository and authenticated account with `gh`; for other hosts, return draft copy.
- Before creating PRs or pushing branch changes, inspect local `gh stack` tracking and remote GitHub stack membership. Follow `$manage-stack` for stack publication.
- Pass descriptions through a temporary file with `--body-file`.
- Update an explicitly targeted ordinary PR with `gh pr edit`.
- For a new ordinary PR, require a non-default branch, clean working tree, and committed scope. Push with upstream tracking and use `gh pr create` with explicit base, head, title, and body. Default to `--draft --assignee @me` unless the user requests otherwise.

## Return the result

Return the proposed title and full Markdown description for drafts, or the PR URL and a brief confirmation after publishing. Keep the explanation in the PR itself and disclose material scope assumptions and verification gaps.
