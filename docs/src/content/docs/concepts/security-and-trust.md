---
title: Security and trust
description: What okfpm guarantees about the OKF bundles you install, what it does not, and how to decide whether to trust a bundle.
---

An OKF bundle is text that agents read and may act on, so installing one is like handing a runbook to a colleague who follows it. okfpm makes sure that what you install is exactly what you pinned and that nobody changes it afterwards. Whether the author of a bundle deserves your trust is a decision okfpm leaves to you.

## What okfpm guarantees

- **Pinned content.** `.okf/okfpm.lock` records the digest of every installed artifact. `okfpm install --frozen-lockfile` installs exactly those artifacts, so every clone and every CI job gets the same content. A tag that moves to other content in the registry shows up in `okfpm outdated`; it is never installed silently.
- **Local changes are detected.** Installed bundles are read-only copies. `okfpm verify` fails when a file of an installed bundle is added, modified or removed, and lists the files. The [Claude Code plugin](../../guides/claude-code/) also refuses agent edits inside installed bundles.
- **Reproducible archives.** The same bundle always gives the same archive and digest. Anyone can rebuild the archive from the source of a bundle with `okfpm pack` and compare its digest with the bundle layer that `okfpm inspect` shows for the published artifact.
- **Bundles stay inside their directory.** Dot files are not part of a bundle, symbolic links never leave it, and `okfpm validate` reports links that point outside it.
- **Reviewed before publishing, if you ask for it.** `okfpm push --require-reviewed` refuses a bundle while any concept lacks a current review by a `human:` actor.
- **Credentials stay where they are.** okfpm reads registry credentials from the `OKFPM_REGISTRY_*` variables or from Docker's configuration, and never writes them anywhere.
- **The npm package comes from its source.** Every release of `okfpm` is published to npm by the release workflow of this repository, with a provenance attestation that links the package to the commit and the workflow that built it. Check it with `npm audit signatures`.

## What okfpm does not guarantee

- **Who published a bundle.** okfpm does not sign bundles or check signatures. The identity behind a bundle is whoever can push to its repository in the registry, so the access control of the registry is the only check.
- **That a `human:` review is genuine.** A `verified` entry such as `by: "human:ada"` is text that the author of the bundle writes. The trust tier tells you what the bundle claims about its reviews, not that the person exists or reviewed it.
- **That the content is correct or harmless.** A bundle can be wrong, out of date, or contain instructions written to mislead an agent. okfpm checks the structure of a bundle, not what it says.

## Before you add a bundle

1. **Prefer publishers you already trust**, and check who owns the registry repository and the source repository behind it.
2. **Read it first.** `okfpm inspect <reference>` shows what was published without downloading it, and `okfpm pull <reference> <directory>` downloads it to a directory outside your project to read it.
3. **Check its trust tiers.** `okfpm validate <directory>` lists every concept that no person has reviewed.
4. **Review every update.** `okfpm update` changes `.okf/okfpm.lock`; review that change in a pull request like any other dependency update, and read what changed in the bundle before merging.
5. **Run `okfpm verify` in CI**, so a local change to an installed bundle never goes unnoticed. See [Install and update OKF bundles](../../guides/consuming-bundles/#in-ci).

## Report a vulnerability

Report vulnerabilities in okfpm privately, as the [security policy](https://github.com/JumpToTheCloud/okfpm/security/policy) explains, never in a public issue.
