# GitHub Workflows

- Do not take workflows from other packages as examples; follow this document and the reference files it refers to.
- Workflows for specific tools are described in their own reference files: `build.yml` in `tests.md`,
  `code-style.yml` in `code-style.md`, `composer-dependency-analyser.yml` in `composer-dependency-analyser.md`,
  `mutation.yml` in `mutation.md`, `static.yml` in `static-analysis.md`.
- When a package already has a workflow described here or in one of these files, check it against the
  corresponding section and fix actual differences only. Do not rewrite a workflow just because it cosmetically
  deviates from the template.
- After changing any workflow, run zizmor with the auditor persona: `make zizmor` when the package `Makefile` has
  the target, otherwise `zizmor --persona auditor`. There must be no findings. Without network access add
  `--offline`: it skips the `known-vulnerable-actions` audit only.

## Common to all

- Workflows are self-contained: all steps are inline, no reusable workflows from other repositories.
- Every trigger has a `paths` filter, so a workflow runs only when a file it depends on changes. `push` runs for the
  `master` branch only. Both triggers of a workflow share one list through a YAML anchor, and `push` goes first
  because it defines the anchor. When there is no `push` trigger, write the list without an anchor.
- `paths` lists the files the workflow depends on; every path must exist in the package and be tracked by git.
  Adjust the list from the template to the package: remove the paths that do not exist in it, and add the
  configuration files it has but the template does not.
- Every `uses:` is pinned to a commit SHA with the tag name in a trailing comment. Dependabot keeps the pins
  up to date, so the pins in a package may be newer than the ones in the templates. When adding a workflow to a
  package, take the pins from the workflows the package already has, and only when there are none from the
  templates. Never change the existing pins of a package to match the templates.
```yaml
uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # v2
```
- `permissions` is always specified. Use `contents: read` by default, `permissions: {}` when the only job that
  needs permissions declares them itself, and grant more than that only to the job that needs it.
- `concurrency` is always specified:
```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```
- Order of top-level keys: `name`, `on`, `permissions`, `concurrency`, `jobs`.
- `actions/checkout` always gets `persist-credentials: false`.

## zizmor.yml

Runs the zizmor security audit of the workflow files themselves.

```yaml
name: zizmor

on:
  push:
    branches: [ 'master' ]
    paths: &paths
      - '.github/**/*.yml'
      - '.github/**/*.yaml'
  pull_request:
    paths: *paths

permissions: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  zizmor:
    name: Run zizmor
    runs-on: ubuntu-latest
    permissions:
      contents: read # needed to clone the repo
    steps:
      - name: Checkout
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Run zizmor
        uses: zizmorcore/zizmor-action@45d7276c9ca790aabd705e31ca99c6185c3e76dd # v0.8.1
        with:
          persona: auditor
          advanced-security: false
          annotations: true
```

## dependabot.yaml

Not a workflow, but part of the CI setup: `.github/dependabot.yaml` keeps Composer dependencies and action pins up
to date. Content:

```yaml
version: 2
updates:
  - package-ecosystem: "composer"
    directory: "/"
    schedule:
      interval: "daily"
    versioning-strategy: "widen"
    cooldown:
      default-days: 7

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    cooldown:
      default-days: 7
```

Only the root `composer.json` is covered (`directory: "/"`): the bin namespaces under `tools/` are not updated
automatically, their constraints name the release that was current when the tool was installed, e.g. `^3.95.32`.
Rector is the exception, it is always kept on the newest release, see `code-style.md`.

## Makefile

Not a workflow, but part of the CI setup: the `zizmor` target of the `Makefile` runs the same audit locally. It comes
with `zizmor.yml`; a package without workflows has no `zizmor` target either. The `Makefile` itself follows
`makefile.md`.

- Image: `ghcr.io/zizmorcore/zizmor`, pinned by digest, never by tag; the version in the description must match the
  pin. Take both from the template below
- `make zizmor ARGS='...'` replaces the default `ARGS` entirely

To update the pin, pull the new version and read the digest from `RepoDigests`, then change the version in the
description together with the digest:

```shell
docker pull ghcr.io/zizmorcore/zizmor:<version>
docker inspect --format '{{index .RepoDigests 0}}' ghcr.io/zizmorcore/zizmor:<version>
```

Without Docker, the same digest is the `Docker-Content-Digest` header of
`GET https://ghcr.io/v2/zizmorcore/zizmor/manifests/<version>` with an anonymous pull token
(`GET https://ghcr.io/token?scope=repository:zizmorcore/zizmor:pull`) and an `Accept` for the image index.

```makefile
zizmor: ARGS ?= --persona auditor --color always
zizmor: ## Run zizmor security audit (1.33.1)
	docker run \
      --volume .:/project:ro \
      --rm \
      ghcr.io/zizmorcore/zizmor@sha256:ecd3ffe6158de1322e05a044ed43749bee12b1dccb7e1a7859bc6ac4b2a1c516 \
      $(ARGS) /project
```
