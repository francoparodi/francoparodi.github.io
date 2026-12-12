# Contributing

## Branches

| Branch | Purpose | Receives changes from |
| --- | --- | --- |
| `main` | published by GitHub Pages | pull requests from `develop` only |
| `develop` | integration branch for the next release | pull requests from short-lived branches |
| `feature/*`, `fix/*`, `docs/*`, `chore/*` | one change each | — |

Direct pushes to `main` and `develop` are not allowed: every change goes
through a pull request that must pass CI, including the **Source branch**
check that enforces the table above.

## Workflow

1. Branch off `develop`: `git switch -c feature/short-description develop`.
2. Commit small, focused changes; run the checks described in the README
   (tests, `pre-commit run --all-files`) before pushing.
3. Open a pull request into `develop` and describe what changed and why.
4. To publish, open a pull request from `develop` into `main`; GitHub Pages
   deploys `main` after the merge.
