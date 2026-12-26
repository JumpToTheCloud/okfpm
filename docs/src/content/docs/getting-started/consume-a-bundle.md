---
title: Consume your first bundle
description: Add an OKF bundle to a repository, install it and let agents read it.
sidebar:
  order: 2
---

A consumer repository installs bundles published by others into `.okf/`, the same way a package manager installs dependencies.

## 1. Initialize the project

```sh
okfpm init
```

`init` creates `.okf/` with an empty `okfpm.yaml` and `okfpm.lock`, the index `.okf/index.md`, the ignore rules `.okf/.gitignore`, and an okfpm block in `AGENTS.md` and `CLAUDE.md` that tells agents how to read the bundles. It keeps the rest of those files untouched.

## 2. Add a bundle

Try it with the bundle that documents okfpm itself, which is public:

```sh
okfpm add ghcr.io/jumptothecloud/okfpm-knowledge:1.0.0-rc.0
```

```text
+ okfpm-knowledge@1.0.0-rc.0
```

The reference names a registry, a repository and a semver range or a tag. okfpm downloads the bundle into `.okf/okfpm-knowledge/`, pins the exact artifact in `.okf/okfpm.lock` and lists it in `.okf/index.md`, where agents start reading.

This example uses an exact tag because `1.0.0-rc.0` is a pre-release, and ranges ignore pre-releases. For a stable bundle, depend on a range such as `^1.2`: okfpm resolves the newest tag that satisfies it.

## 3. Commit the project files

```sh
git add .okf AGENTS.md CLAUDE.md
git commit -m "chore: consume the okfpm knowledge bundle"
```

Only `okfpm.yaml`, `okfpm.lock`, `index.md` and `.gitignore` are versioned. The installed bundles are read-only copies whose source of truth is the registry, so `.okf/.gitignore` keeps them out of git.

## 4. Install on another machine

```sh
okfpm install --frozen-lockfile
```

Anyone who clones the repository, and every CI job, gets exactly the artifacts the lock pins. Check what is installed, and that nobody changed it:

```sh
okfpm list
okfpm verify
```

```text
okfpm-knowledge@1.0.0-rc.0 - okfpm knowledge
Every installed bundle is intact.
```

Read [Consuming bundles](../../guides/consuming-bundles/) for updates, CI and local changes.
