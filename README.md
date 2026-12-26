# okfpm

[![OKF v0.3](https://img.shields.io/badge/OKF-v0.3-0A7EA4)](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757?logo=claude&logoColor=white)](plugins/okfpm/)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org/)
[![built with projen](https://img.shields.io/badge/built%20with-projen-ffd43b)](https://projen.io/)

[![npm version](https://img.shields.io/npm/v/okfpm?logo=npm)](https://www.npmjs.com/package/okfpm)
[![Node.js version](https://img.shields.io/node/v/okfpm?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![unpacked size](https://img.shields.io/npm/unpacked-size/okfpm)](https://www.npmjs.com/package/okfpm)
[![license](https://img.shields.io/github/license/JumpToTheCloud/okfpm)](LICENSE)
[![docs](https://img.shields.io/website?url=https%3A%2F%2Fokfpm.dev&label=docs)](https://okfpm.dev/)

[![integration](https://github.com/JumpToTheCloud/okfpm/actions/workflows/integration.yml/badge.svg?branch=main)](https://github.com/JumpToTheCloud/okfpm/actions/workflows/integration.yml)
[![e2e](https://github.com/JumpToTheCloud/okfpm/actions/workflows/e2e.yml/badge.svg?branch=main)](https://github.com/JumpToTheCloud/okfpm/actions/workflows/e2e.yml)
[![knowledge](https://github.com/JumpToTheCloud/okfpm/actions/workflows/knowledge.yml/badge.svg?branch=main)](https://github.com/JumpToTheCloud/okfpm/actions/workflows/knowledge.yml)
[![release](https://github.com/JumpToTheCloud/okfpm/actions/workflows/release.yml/badge.svg)](https://github.com/JumpToTheCloud/okfpm/actions/workflows/release.yml)

okfpm is a package manager for [Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format) (OKF) bundles. It validates bundles, publishes them to any OCI registry as deterministic artifacts, and installs them into the `.okf/` directory of a repository, pinned in a lock file. A repository can also write its own bundles next to its code, and okfpm keeps the instructions of `AGENTS.md` and `CLAUDE.md` in step, so agents know how to read and write that knowledge.

```sh
npm install --global okfpm
okfpm init
okfpm add ghcr.io/jumptothecloud/okfpm-knowledge:^1.0
```

Read the documentation at <https://okfpm.dev/>.

## What is in this repository

| Path | What it is |
|---|---|
| `packages/cli/` | The `okfpm` CLI, published to npm |
| `plugins/okfpm/` | The okfpm plugin for Claude Code, served by the marketplace in `.claude-plugin/` |
| `docs/` | The documentation site, built with Astro Starlight |
| `knowledge/` | The OKF bundles written in this repository, one per subdirectory. `knowledge/okfpm/` summarizes the documentation for agents and is published to `ghcr.io/jumptothecloud/okfpm-knowledge` |

Install the Claude Code plugin with:

```sh
claude plugin marketplace add JumpToTheCloud/okfpm
claude plugin install okfpm@okfpm
```

## The knowledge bundles

Every OKF bundle of this repository lives in its own subdirectory of `knowledge/`. To add one, run `okfpm init --author knowledge/<bundle>` and then `npx projen`: every build validates each bundle, and every release publishes, under the release version, those whose `index.md` sets `x-okfpm-repository`. A bundle is published only when a person has reviewed every concept: `okfpm push --require-reviewed` refuses a concept without a current `verified` entry from a `human:` id. The same rule guards `main`: on every pull request, the check "Every concept is reviewed" (`npx projen knowledge:review`) fails while a concept is not reviewed, and the pull request cannot be merged.

`knowledge/okfpm/` is written by hand and kept in step with `docs/`.

The `log.md` of each bundle is its change history. It always has one line per concept and per change, under the `## YYYY-MM-DD` section of the day, newest first:

```markdown
* **Creation**: Added [okfpm push](reference/cli/push.md), a Reference, from `okfpm push --help` and the "CLI commands" page of the okfpm documentation.
* **Update**: [okfpm push](reference/cli/push.md) describes `--require-reviewed`, from `okfpm push --help`.
* **Verification**: human:antonio-marquez reviewed and confirmed [okfpm push](reference/cli/push.md).
```

Never write one line for several concepts: a change that touches ten concepts writes ten lines.

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) to set up the repository and open a pull request. Report vulnerabilities privately, as [SECURITY.md](SECURITY.md) explains.

## License

Apache-2.0
