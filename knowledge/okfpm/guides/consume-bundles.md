---
type: "Guide"
title: "Consume bundles"
description: "Add, install, update, verify and list the OKF bundles a repository depends on."
tags:
  - "consume"
  - "install"
  - "lock"
sources:
  - id: "docs"
    resource: "https://okfpm.dev/guides/consuming-bundles/"
    title: "okfpm documentation: Consuming bundles"
  - id: "first-bundle"
    resource: "https://okfpm.dev/getting-started/consume-a-bundle/"
    title: "okfpm documentation: Consume your first bundle"
generated:
  by: "claude-code/claude-opus-5-5"
  at: "2026-12-26T22:55:12Z"
verified:
  - by: "human:antonio-marquez"
    at: "2026-12-21T20:50:48Z"
  - by: "human:antonio-marquez"
    at: "2026-12-26T21:57:54Z"
  - by: "human:antonio-marquez"
    at: "2026-12-26T22:59:32Z"
---
# Consume bundles

A consumer repository installs bundles published by others into `.okf/<name>/`, pinned in `.okf/okfpm.lock`.[^docs]

1. `okfpm init` creates `.okf/` and the okfpm block of `AGENTS.md` and `CLAUDE.md`.
2. `okfpm add <registry>/<repository>:<range or tag>` resolves the highest release tag in a range such as `^1.2`, installs it and locks it. The public bundle `ghcr.io/jumptothecloud/okfpm-knowledge:^1.0` works as a first try.[^first-bundle]
3. Commit `.okf/okfpm.yaml`, `.okf/okfpm.lock`, `.okf/index.md` and `.okf/.gitignore`. The installed bundles are read-only and ignored by git: their source of truth is the registry.
4. Elsewhere, and in CI, `okfpm install --frozen-lockfile` installs exactly what the lock pins.

A requirement is a semver range, such as `^1.2`, which ignores pre-releases, or a tag used as is, such as `stable`.

| Task | Command |
|---|---|
| Find newer versions | [okfpm outdated](../reference/cli/outdated.md) |
| Update within the ranges | [okfpm update](../reference/cli/update.md) |
| Check nothing changed | [okfpm verify](../reference/cli/verify.md) |
| Discard local changes | `okfpm install --force` |
| See what is installed | [okfpm list](../reference/cli/list.md) |

Public bundles need no credentials in CI. For a private registry, the job sets `OKFPM_REGISTRY_HOST`, `OKFPM_REGISTRY_USERNAME` and `OKFPM_REGISTRY_PASSWORD`; on GitHub Container Registry, the workflow's `GITHUB_TOKEN` works when the job has `packages: read` and the package grants the repository access. The variables log in to one registry; for several, log in to each with `docker login`.[^docs] See [Environment variables](../reference/environment.md).

Never edit an installed bundle: changes belong in the repository that publishes it.

[^docs]: From the Consuming bundles guide of the okfpm documentation.
[^first-bundle]: From the Consume your first bundle page of the okfpm documentation.
