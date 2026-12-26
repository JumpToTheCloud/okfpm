# Contributing to okfpm

Thanks for helping. This guide explains how to set up the repository, make a change and open a pull request. [AGENTS.md](AGENTS.md) holds the full conventions, for people and for coding agents alike.

## Before you start

- For a bug, open an issue with the bug report template first, unless the fix is small and obvious.
- For a new feature or a change in behavior, open an issue with the feature request template and agree on the approach before writing code.
- To report a vulnerability, follow [SECURITY.md](SECURITY.md) instead: never in a public issue.

## Set up

You need:

- Node.js 22.12 or later, and 22.23.4 or later to build the documentation site;
- pnpm 11, the version in the `packageManager` field of `package.json`;
- Docker, only for the integration tests against a local registry;
- `git` and `npm`, for the end-to-end tests.

```sh
pnpm install
npx projen build
```

`npx projen build` synthesizes the configuration, compiles, lints, tests and bundles every package, and builds the documentation site. A change is ready when it passes and leaves no uncommitted generated files.

## How the repository works

- It is a projen monorepo: `packages/cli/` is the `okfpm` CLI, `plugins/okfpm/` the Claude Code plugin, `docs/` the documentation site and `knowledge/okfpm/` the OKF bundle that summarizes the documentation for agents.
- projen generates every configuration file from `.projenrc.ts` and `projenrc/`. Never edit a generated file, such as a `package.json`, a workflow or `astro.config.mjs`: change the projen code and run `npx projen`. Add dependencies through projen, never with `pnpm add`.
- The CLI has no runtime dependencies. Keep it that way.

| Command | What it does |
|---|---|
| `npx projen build` | Build and test everything |
| `cd packages/cli && npx projen test` | CLI unit tests with coverage |
| `cd packages/cli && npx projen test:watch` | CLI unit tests in watch mode |
| `npx projen test:e2e` | End-to-end tests with the release tarball |
| `npx projen docs:dev` | Serve the documentation site with live reload |
| `npx projen knowledge:review` | Validate the knowledge bundle and require a human review of every concept |

## Code style

- Everything in the repository is written in English: code, tests, documentation, commits and pull requests.
- TypeScript, object-oriented: one class per file, dependencies through the constructor.
- No inline comments: document every exported class, interface and member with JSDoc.
- ESLint and Prettier run in the build with `--fix`; do not disable rules inline.

## Tests

Every new behavior comes with tests, and every bug fix with a regression test. Unit tests live in `packages/cli/test/` and mirror `src/`; they never reach the network or your Docker credentials. See the Tests section of [AGENTS.md](AGENTS.md) for the helpers and the integration and end-to-end tests.

## Documentation and knowledge

- Document a change to the CLI in the same pull request, in `docs/src/content/docs/`.
- Keep `knowledge/okfpm/` in step with the documentation: update the matching concept, its `generated` field and `log.md`.
- A concept that changes in meaning needs a new review by a person. The "Every concept is reviewed" check fails until every concept has a current `verified` entry from a `human:` id. Only record a review for yourself, under your own id, and never for someone else.

## Commits and pull requests

- Use [Conventional Commits](https://www.conventionalcommits.org/): one scope per commit, a subject in the imperative of at most 72 characters. The scopes are `cli`, `plugin`, `marketplace`, `docs`, `release`, `repo` and `ci`.
- `feat` and `fix` commits reach the changelog: write them for the people who use okfpm.
- Work on a branch and open a pull request into `main` with the pull request template. Every required check must pass before it can be merged.

## License

okfpm is licensed under the [Apache License 2.0](LICENSE). As section 5 of the license says, any contribution you submit is under the same license.
