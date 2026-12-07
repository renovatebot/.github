![test](https://github.com/renovatebot/.github/workflows/test/badge.svg)

# .github

This repository contains the basic Renovate configuration that is used in all other renovatebot repositories.

## Verify `actions.lock`

Repositories with a `.github/workflows/actions.lock` call the reusable workflow:

```yaml
jobs:
  verify-actions-lock:
    uses: renovatebot/.github/.github/workflows/verify-actions-lock.yml@main
```

The calling repository's `actions.lock` pins `@main` to a commit; the preset updates that pin monthly.

Renovate writes the lockfile with the `gh actions-lock` release in `constraints.ghActionsLock` (`default.json`).
The workflow reads that release from `main` when it runs, so both always use the same release, even with an older pin.
Repositories must not override `constraints.ghActionsLock`.
