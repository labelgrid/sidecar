# LabelGrid Fork of hammerstone/sidecar

Upstream: https://github.com/aarondfrancis/sidecar

This fork exists because upstream is effectively unmaintained (last merged PR
July 2025; Laravel 12 PR took ~4 months; Laravel 13 PRs #167, #168 open since
Feb/Mar 2026 with no response).

## Package identity

The composer package name remains `hammerstone/sidecar` so downstream code and
imports (`Hammerstone\Sidecar\...`) do not change. Fork is consumed via a VCS
repository entry in the consumer's `composer.json`.

## Branch layout

- `main` — tracks upstream `main` (do not commit directly here)
- `labelgrid-main` — default working branch; rebased on top of upstream `main`
  with LabelGrid patches applied

## Active patches

- Laravel 13 support — adds `|^13.0` to `illuminate/*` and `|^11.0` to
  `orchestra/testbench` in `composer.json`. Mirrors upstream PR #167.

## Rebase procedure

When upstream publishes a new release:

```
git remote add upstream https://github.com/aarondfrancis/sidecar.git  # first time only
git fetch upstream
git checkout main && git merge --ff-only upstream/main && git push origin main
git checkout labelgrid-main && git rebase main
# resolve conflicts in composer.json if upstream adjusted constraints
git push --force-with-lease origin labelgrid-main
```

Tag a new release: `v0.7.99-labelgrid.N` where N increments per fork release.

## Consuming the fork

In the consumer `composer.json`:

```json
{
  "repositories": [
    { "type": "vcs", "url": "https://github.com/labelgrid/sidecar.git" }
  ],
  "require": {
    "hammerstone/sidecar": "dev-labelgrid-main as 0.7.99"
  }
}
```

Or pin to a tag for reproducibility:

```json
"hammerstone/sidecar": "0.7.99-labelgrid.1 as 0.7.99"
```

## When to replace instead of patch

Keep forking as long as upstream patches are composer-only. If a future Laravel
release requires real code changes to sidecar internals, re-evaluate migration
to Bref (brefphp/bref) before investing in source-level fork maintenance.
