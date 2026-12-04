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

Renovate writes the lockfile with the `gh actions-lock` release in `constraints.ghActionsLock` (`default.json`).
The workflow verifies with the same release, so bump these together:

- `constraints.ghActionsLock` in `default.json`
- the `version` input default and the `github/gh-actions-lock@verify/vX.Y.Z` ref in `.github/workflows/verify-actions-lock.yml`

A repository that overrides `constraints.ghActionsLock` passes the same release as the `version` input.
