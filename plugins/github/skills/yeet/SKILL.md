---
name: "yeet"
description: "Publish local changes to GitHub by confirming scope, committing intentionally, pushing the branch, and opening or reporting a pull request using local `git` and GitHub CLI (`gh`)."
---

# GitHub Publish Changes

## Overview

Use this skill only when the user explicitly wants the full publish flow from the local checkout: branch setup if needed, staging, commit, push, and opening a pull request.

This workflow is local-first and CLI-only:

- Use local `git` for branch creation, staging, commit, and push.
- Use GitHub CLI `gh` for repository discovery, default-branch discovery, existing PR lookup, and PR creation.
- Do not use the GitHub app connector for PR publishing in this workflow. It can have different repository access or head-branch semantics than the local checkout.

## Prerequisites

- Require GitHub CLI `gh`. Check `gh --version`. If missing, ask the user to install `gh` and stop.
- Require authenticated `gh` session. Run `gh auth status`. If not authenticated, ask the user to run `gh auth login` (and re-run `gh auth status`) before continuing.
- If `GITHUB_TOKEN` is set and `gh` reports an org-blocked token, rerun `gh` commands with `env -u GITHUB_TOKEN` so the CLI can use its keyring OAuth session.
- Require a local git repository with a clean understanding of which changes belong in the PR.

## Naming conventions

- Branch: `codex/{description}` when starting from main/master/default.
- Commit: `{description}` (terse).
- PR title: `[codex] {description}` summarizing the full diff.

## Workflow

1. Confirm intended scope.
   - Run `git status -sb` and inspect the diff before staging.
   - If the working tree contains unrelated changes, do not default to `git add -A`. Ask the user which files belong in the PR.
2. Determine the branch strategy.
   - If on `main`, `master`, or another default branch, create `codex/{description}`.
   - Otherwise stay on the current branch.
3. Stage only the intended changes.
   - Prefer explicit file paths when the worktree is mixed.
   - Use `git add -A` only when the user has confirmed the whole worktree belongs in scope.
4. Commit tersely with the confirmed description.
5. Run the most relevant checks available if they have not already been run.
   - If checks fail due to missing dependencies or tools, install what is needed and rerun once.
6. Push with tracking: `git push -u origin $(git branch --show-current)`.
7. Open or report the draft PR with `gh`.
   - Derive `repository_full_name` from the local checkout with `gh repo view --json nameWithOwner`.
   - Derive `head_branch` from `git branch --show-current`.
   - Derive `base_branch` from the user request when specified; otherwise use `gh repo view --json defaultBranchRef`.
   - Check for an existing PR first: `gh pr view --json number,url,state,isDraft,headRefName,baseRefName` or `gh pr list --head "$branch" --json number,url,state,isDraft`.
   - If a PR already exists, report that PR link instead of trying to create a duplicate.
   - Write the PR body to a temp file with real newlines so markdown renders cleanly.
   - Create the PR non-interactively: `GH_PROMPT_DISABLED=1 GIT_TERMINAL_PROMPT=0 gh pr create --draft --base "$base_branch" --head "$head_branch" --title "$title" --body-file "$body_file"`.
8. Summarize the result with branch name, commit, PR target, validation, and anything the user still needs to confirm.

## Write Safety

- Never stage unrelated user changes silently.
- Never push without confirming scope when the worktree is mixed.
- Default to a draft PR unless the user explicitly asks for a ready-for-review PR.
- If the repository does not appear to be connected to an accessible GitHub remote, stop and explain the blocker before making assumptions.

## PR Body Expectations

The PR description should use real Markdown prose and cover:

- what changed
- why it changed
- the user or developer impact
- the root cause when the PR is a fix
- the checks used to validate it
