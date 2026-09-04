# Key Concepts

## Base Branches
Long-lived branches like `main`, `develop`. They are the foundation of your workflow.

## Topic Branches
Short-lived branches like `feature/`, `release/`, `hotfix/`. They are created, worked on, and merged back.

## Merge Strategies
- **merge** – Standard merge commit.
- **squash** – Squash all commits into one.
- **rebase** – Linear history without merge commits.
- **cherry-pick** – Selectively apply commits (P2).
- **rebase-merge** – Rebase then create a merge commit (P2).

## Resumable Finish
If a conflict occurs, gitwe saves its state. You can `--continue` after resolving, or `--abort` to cancel.

## Hooks
Scripts that run at lifecycle events (pre-start, post-finish, etc.). Receive environment variables like `GITWE_BRANCH_TYPE` and `GITWE_BRANCH_NAME`.
