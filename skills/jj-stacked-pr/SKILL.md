---
name: jj-stacked-pr
description: Manage pi-jj stacked PR workflows safely. Use when the user wants jj stack status, PR planning, or publishing/updating stacked PRs with GitHub.
---

# JJ Stacked PR Flow

Use this skill for stack-aware PR workflows in repositories using the `pi-jj` extension.

## Goals

- Inspect stack state before publishing.
- Prefer a safe dry-run first.
- Publish or update PRs only after explicit user confirmation.
- Never block the agent turn on an interactive TUI menu.

## Agent workflow

Use `jj_stack_pr_flow` directly. Tool calls run headlessly and return command notifications in the tool result.

1. `action: "status"`
2. Optionally `action: "plan"` when base/head mapping needs review.
3. `action: "publish", dryRun: true`
4. Ask for confirmation unless the user already explicitly requested publishing or landing.
5. `action: "publish", dryRun: false` (optionally `draft: true`).
6. `action: "sync"` to refresh PR state and labels.
7. After all PRs merge, optionally dry-run and execute `action: "close"`.

Read and validate the returned notification text after every tool call. Do not treat “Executed” alone as evidence that a PR was created; require a PR number/URL or verify with non-interactive `gh pr view`/`gh pr list`.

## Safety rules

- Do **not** publish non-dry-run unless the user explicitly asks.
- Keep `queue` false. Never queue `/jj-stack-status`, `/jj-pr-plan`, `/jj-pr-publish`, or `/jj-stack-close`; queued slash commands can open interactive TUI selectors and stall the workflow.
- If the repository is not initialized for jj, use `action: "init"` or ask the user first if uncertain.
- If publishing fails due to authentication, instruct the user to run `gh auth login`.
- After publishing, summarize PR numbers/URLs and next actions.
- “Land this” means publish and merge, not merely create a PR. Follow repository merge-queue policy and verify the merged state.

## If the tool is unavailable

Do not inject or queue pi-jj slash commands from an agent turn. Use direct, non-interactive `jj`, `git`, and `gh` commands, or ask the user to run the interactive slash command manually. Always inspect repository state before mutating bookmarks or PRs.
