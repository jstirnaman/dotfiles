---
name: git-workflow
description: Personal git, commit, PR, hooks, and worktree conventions. Apply whenever committing, staging, pushing, opening or describing a pull request, configuring pre-commit hooks, or setting up worktrees for parallel agents. Triggers on git commit/push/PR tasks, commit message authoring, branch decisions, prek/pre-commit setup, or spawning parallel subagents that need isolated working directories. Use this automatically before committing or writing PR descriptions, even if the user doesn't ask about conventions.
---

# Git Workflow

## Before committing
1. Re-read your changes for unnecessary complexity, redundant code, and unclear naming
2. Run relevant tests — not the full suite
3. Run linters and type checker — fix everything before committing

## Commits
- Imperative mood, ≤72 char subject line, one logical change per commit
- Never amend/rebase commits already pushed to shared branches
- Never push directly to the repo's default branch (`main`, `master`, or whatever it uses) — use feature branches and PRs. Check with `git symbolic-ref --short refs/remotes/origin/HEAD`. Push there only when the user explicitly asks.
- Never commit secrets, API keys, or credentials — use `.env` files (gitignored) and environment variables

## Hooks and worktrees
- Follow the hook setup the repo already defines: a tracked hooks directory set with `core.hooksPath` (such as `.githooks/`), `lefthook.yml`, `prek.toml`, or `.pre-commit-config.yaml`. Read the repo's AGENTS.md, CONTRIBUTING.md, or TESTING.md for it. Don't install a second hook manager over it.
- Install prek (`prek install`) only in a repo that defines no hooks. Then run `prek run` before committing, and configure auto-updates: `prek auto-update --cooldown-days 7`
- Files in `.git/hooks` are local to one clone, not repo configuration. Don't infer a repo's hook tool from them, and don't add or remove them unless the user asks.
- Parallel subagents require worktrees. Each subagent MUST work in its own worktree (`wt switch <branch>`), not the main repo. Never share working directories.

## Pull requests
Describe what the code does now — not discarded approaches, prior iterations, or alternatives. Only describe what's in the diff.

Use plain, factual language. A bug fix is a bug fix, not a "critical stability improvement." Avoid: critical, crucial, essential, significant, comprehensive, robust, elegant.
