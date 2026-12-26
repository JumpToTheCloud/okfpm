# Security policy

## Supported versions

Security fixes go into the latest release of okfpm: the npm package `okfpm`, the Claude Code plugin `okfpm` and the knowledge bundle `ghcr.io/jumptothecloud/okfpm-knowledge`. Older releases do not get fixes; update to the latest one.

## Report a vulnerability

Report vulnerabilities privately through [GitHub private vulnerability reporting](https://github.com/JumpToTheCloud/okfpm/security/advisories/new). Do not open a public issue, pull request or discussion for a vulnerability.

Include, as far as you can:

- the version of okfpm, and of Node.js and the operating system;
- the part affected: the CLI, the library API, the Claude Code plugin or its hooks, the release workflows or the knowledge bundle;
- the steps to reproduce it, with a minimal bundle or project when one helps;
- what an attacker could do with it.

The maintainers confirm the report, agree on the fix with you, publish it in a new release together with a GitHub security advisory, and credit you in the advisory unless you prefer otherwise.

## Scope

In scope: the code and the release process of this repository, and the artifacts it publishes.

Out of scope: the content of bundles that other people publish, which belongs to their publishers, and the security of the OCI registries that store bundles.

## How okfpm handles trust

[Security and trust](https://okfpm.dev/concepts/security-and-trust/) explains what okfpm guarantees about the bundles you install, what it does not guarantee, and how to decide whether to trust a bundle.
