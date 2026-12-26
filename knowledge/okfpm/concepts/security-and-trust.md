---
type: "Concept"
title: "Security and trust"
description: "What okfpm guarantees about installed bundles, what it does not, and how to decide whether to trust a bundle."
tags:
  - "security"
  - "trust"
  - "lock"
sources:
  - id: "docs"
    resource: "https://okfpm.dev/concepts/security-and-trust/"
    title: "okfpm documentation: Security and trust"
  - id: "policy"
    resource: "https://github.com/JumpToTheCloud/okfpm/blob/main/SECURITY.md"
    title: "okfpm security policy"
generated:
  by: "claude-code/claude-opus-5-5"
  at: "2026-12-26T22:31:32Z"
verified:
  - by: "human:antonio-marquez"
    at: "2026-12-26T22:23:04Z"
  - by: "human:antonio-marquez"
    at: "2026-12-26T22:34:43Z"
---
# Security and trust

A bundle is text that agents read and may act on. okfpm guarantees that what a project installs is what it pinned and that nobody changes it afterwards; whether to trust the author of a bundle is the decision of the project.[^docs]

okfpm guarantees:

- Pinned content: `.okf/okfpm.lock` records the digest of every artifact, `okfpm install --frozen-lockfile` installs exactly those, and a moved tag shows up in `okfpm outdated` instead of being installed.
- Detected local changes: `okfpm verify` fails and lists every added, modified or removed file of an installed bundle; the [Claude Code plugin](../guides/claude-code.md) refuses agent edits inside installed bundles.
- Reproducible archives: `okfpm pack` rebuilds the same archive and digest that `okfpm inspect` shows for the published bundle layer.
- Bundles stay inside their directory: dot files are excluded, symbolic links never leave the bundle, and `okfpm validate` reports links outside it.
- Review before publishing with `okfpm push --require-reviewed`.
- Credentials are read from the `OKFPM_REGISTRY_*` variables or Docker's configuration and never written.
- Since 1.0.0-rc.1, the release workflow of `JumpToTheCloud/okfpm` signs every version of `ghcr.io/jumptothecloud/okfpm-knowledge` by digest with keyless cosign.
- The npm package is published by the release workflow with a provenance attestation, checked with `npm audit signatures`.

okfpm does not guarantee:

- Who published a bundle: okfpm itself does not sign bundles or check signatures when it installs them. Unless the publisher signs a bundle and the consumer checks the signature, the access control of the registry is the only check. Publishers can sign their bundles in CI, as [Publish bundles](../guides/publish-bundles.md) explains.
- That a `human:` review is genuine: a `verified` entry is text written by the author of the bundle.
- That the content is correct or harmless: okfpm checks the structure, not what a bundle says.

To check the okfpm knowledge bundle, run `cosign verify` with `--certificate-identity https://github.com/JumpToTheCloud/okfpm/.github/workflows/release.yml@refs/heads/main` and `--certificate-oidc-issuer https://token.actions.githubusercontent.com`, then check that `okfpm list --json` shows the digest it verified.[^docs]

Before adding a bundle, prefer known publishers, check its signature when the publisher signs it, read it with `okfpm inspect` or `okfpm pull`, list its unreviewed concepts with `okfpm validate`, review every lock change from `okfpm update` in a pull request, and run `okfpm verify` in CI.

Vulnerabilities in okfpm are reported privately, through GitHub private vulnerability reporting, never in a public issue.[^policy]

[^docs]: From the Security and trust page of the okfpm documentation.
[^policy]: From the security policy of the okfpm repository.
