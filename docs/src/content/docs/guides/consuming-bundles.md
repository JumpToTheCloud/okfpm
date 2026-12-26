---
title: Install and update OKF bundles
description: Install, update, verify and list the OKF bundles a repository depends on.
sidebar:
  label: Consuming bundles
  order: 1
---

## Requirements

Every bundle of `.okf/okfpm.yaml` has a name and a requirement: `<registry>/<repository>:<range or tag>`.

```yaml title=".okf/okfpm.yaml"
bundles:
  runbooks: ghcr.io/acme/runbooks:^1.2
  glossary: registry.example.com/kb/glossary:stable
agentsFiles:
  - AGENTS.md
```

- A semver range (`^1.2`, `~1.4.0`, `>=2 <3`) picks the highest release tag that satisfies it, ignoring pre-releases.
- Anything else is a tag, used as is, such as `stable` or `1.4.0`.
- The name is the directory under `.okf/`. `okfpm add` takes it from the last segment of the repository; pass `--name` to choose another.

## Install

| Command | What it does |
|---|---|
| `okfpm install` | Installs what the lock pins, resolving the requirements that are not locked yet |
| `okfpm install --frozen-lockfile` | Installs exactly what the lock pins and fails if it is out of date. Use it in CI |
| `okfpm update [names...]` | Installs the newest versions the requirements allow and updates the lock |
| `okfpm remove <name>` | Removes a bundle from the manifest, the lock and `.okf/` |

Downloads are kept in a shared, content-addressed cache, so installing the same artifact twice never downloads it twice.

## Check for updates

```sh
okfpm outdated
```

For every bundle, `outdated` shows the version the lock pins, the one `okfpm update` would install and the newest release, also when that release is outside the range. A tag that moved to other content also counts as an update. It never changes the project.

## Verify

```sh
okfpm verify
```

`verify` fails when a bundle is missing, not locked or modified, and lists the files that changed. Installed bundles are read-only: their source of truth is the registry recorded in the lock, so a change belongs in the repository that publishes the bundle. To discard local changes:

```sh
okfpm install --force
```

`install` and `update` refuse to overwrite a modified bundle without `--force`.

## List

```sh
okfpm list
```

`list` (or `ls`) shows every bundle with the version the lock pins, its title and whether it is intact, modified, missing or not locked yet, and the bundles the project writes itself. It works offline.

## In CI

```yaml title=".github/workflows/knowledge.yml"
- run: npx okfpm install --frozen-lockfile
- run: npx okfpm verify
```

Public bundles need no credentials. To install from a private registry, give the job its credentials in the `OKFPM_REGISTRY_*` variables; see [Environment variables](../../reference/environment/). For a private bundle on GitHub Container Registry, the workflow's `GITHUB_TOKEN` is enough when the job can read packages and the package grants the repository access in its settings (Manage Actions access):

```yaml title=".github/workflows/knowledge.yml"
permissions:
  contents: read
  packages: read
jobs:
  knowledge:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: 22
      - run: npx okfpm install --frozen-lockfile
        env:
          OKFPM_REGISTRY_HOST: ghcr.io
          OKFPM_REGISTRY_USERNAME: ${{ github.actor }}
          OKFPM_REGISTRY_PASSWORD: ${{ secrets.GITHUB_TOKEN }}
      - run: npx okfpm verify
```

The variables log in to one registry. For bundles from several private registries, log in to each with `docker login` in an earlier step, as for [publishing](../publishing/#credentials).

Every command that reports something accepts `--json`; see [JSON output](../../reference/json-output/).
