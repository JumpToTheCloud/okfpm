---
title: How to share knowledge for AI agents across repositories
description: "Stop copying runbooks between repositories: version knowledge for AI agents as OKF bundles, publish it to an OCI registry and install it with a lock file."
date: 2026-12-23
lastUpdated: 2026-12-26
authors:
  - name: Antonio Márquez Pérez
    title: Founder of Jump to the Cloud · AWS Certified Solutions Architect – Professional
    picture: /authors/antonio-marquez-perez.jpg
    url: https://github.com/antonio-marquez-perez
tags:
  - okf
  - ai-agents
  - guides
cover:
  alt: "Share knowledge for AI agents across repositories: validate, push and add an OKF bundle with okfpm."
  image: ../../../assets/blog/share-okf-bundles-across-repositories.png
head:
  - tag: meta
    attrs:
      property: og:image
      content: https://jumptothecloud.github.io/okfpm/og/share-okf-bundles-across-repositories.png
  - tag: meta
    attrs:
      property: og:image:alt
      content: "Share knowledge for AI agents across repositories: validate, push and add an OKF bundle with okfpm."
  - tag: meta
    attrs:
      name: twitter:image
      content: https://jumptothecloud.github.io/okfpm/og/share-okf-bundles-across-repositories.png
  - tag: meta
    attrs:
      property: article:published_time
      content: "2026-12-23T00:00:00Z"
  - tag: meta
    attrs:
      property: article:modified_time
      content: "2026-12-26T00:00:00Z"
excerpt: Every repository your AI agents work in needs the same runbooks, conventions and decisions. Copying them works once. This is how to version that knowledge, publish it once and install it everywhere, with a lock file and a review step.
---

:::note[In short]
To share knowledge for AI agents across repositories, treat it as a dependency. Write it once as an Open Knowledge Format (OKF) bundle in the repository that owns it, have a person review it, and publish it to an OCI registry with a semantic version. Every other repository installs it with okfpm, pins the exact content in a lock file and checks in CI that nobody changed it.
:::

Every repository an AI coding agent works in needs context that is not in the code: how the team deploys, which conventions it follows, what a metric means, why a decision was taken. The first repository gets that knowledge as a few Markdown files. The second gets a copy. By the fifth, there are five versions of the same runbook, and nobody knows which one is right, least of all the agent that reads it.

This article explains why copying knowledge between repositories breaks down, compares the usual ways to share it, and walks through a workflow that treats knowledge like any other dependency: written once, reviewed, versioned, published to a registry and installed with a lock file. The examples use [okfpm](../../), a package manager for [Open Knowledge Format (OKF)](https://github.com/open-knowledge-format/open-knowledge-format) bundles, but the reasoning applies to any team that gives agents shared context.

## Why copying knowledge between repositories fails

Copying a folder of Markdown files into another repository looks harmless. The trouble starts the day the original changes.

- **Copies drift.** Someone fixes a step of the incident runbook in one repository. The other copies keep the old step, and an agent following one of them does the wrong thing with full confidence.
- **There is no version.** A copied file says nothing about where it came from or how old it is. You cannot ask "which repositories still have the runbook from before the migration?"
- **Nobody owns the copy.** When the same text lives in five places, every team edits its own copy, or none does. Reviews happen in one repository and not in the others.
- **Agents cannot judge it.** An agent reads whatever is in front of it. Without a record of who wrote a page, when, and whether a person checked it, the agent treats a stale draft and a reviewed procedure the same way.

Humans cope with this by asking a colleague. Agents do not: they act on what they read. Shared knowledge for agents needs the guarantees we already expect from shared code.

## Ways to share knowledge across repositories

There are several ways to keep the same knowledge in more than one repository. Each one solves part of the problem.

| Approach | What works | What does not |
|---|---|---|
| Copy the files | Simple, no tooling | Copies drift, no version, no record of review |
| Git submodules | One source of truth, pinned to a commit | Pins a whole repository, awkward to update, no notion of compatible versions |
| A monorepo | Everything in one place | Only works if every consumer lives in the same repository |
| An npm or Python package | Versions and ranges | Ties knowledge to one language ecosystem and its registry |
| A package manager for knowledge | Versions, ranges, a lock file, any OCI registry, review before publishing | One more tool to adopt |

If your knowledge is only read by people, or only used in one repository, a plain folder of Markdown is enough and you do not need any of this. The last row starts to pay off when several repositories, and the agents working in them, depend on the same knowledge and it changes over time.

## What an OKF bundle is

The [Open Knowledge Format](../../concepts/okf-bundles/) defines how to write knowledge that both people and agents can rely on. An OKF bundle is a directory of Markdown files with YAML frontmatter:

- The root `index.md` is the entry point and describes the bundle: its OKF version, title, description and license.
- Every Markdown file with a `type` in its frontmatter is a concept: a playbook, a metric, a decision, a policy.
- Each concept records its provenance. `sources` lists where it comes from, `generated` says which tool wrote it and when, and `verified` records who confirmed it.

That provenance is what lets an agent tell a reviewed procedure from an unreviewed draft. A concept with no verification is `unverified`, one confirmed only by machines is `machine-confirmed`, and one confirmed by a person is `human-reviewed`. A concept can also be marked `draft` or `deprecated`, and can say when it should be checked again with `stale_after`.

Because a bundle is just files, it is easy to review in a pull request. What OKF does not define is how to move a bundle from the repository that writes it to the repositories that use it. That is the job of okfpm.

## Share an OKF bundle step by step

The workflow has two sides: one repository owns and publishes the bundle, and every other repository installs it.

![One owner repository validates, reviews and pushes an OKF bundle to an OCI registry. Three consumer repositories install the same version, pin it in .okf/okfpm.lock and their agents read it from .okf/index.md.](../../../assets/blog/share-knowledge-flow.svg)

### 1. Declare the bundle in the repository that owns it

In the repository that is the source of truth for the knowledge, declare the directory of the bundle:

```sh
okfpm init --author wiki
```

okfpm lists `wiki` under `authored` in `.okf/okfpm.yaml` and creates a minimal root `index.md` if there is none. It also adds a block to `AGENTS.md` and `CLAUDE.md` with the rules agents follow when they write the bundle: only write what a source supports, give every concept a `type`, a description and tags, cite sources, record authorship, and never record a verification themselves. [Write an OKF bundle for your repository](../../guides/writing-bundles/) covers those rules in detail.

### 2. Validate it like code

```sh
okfpm validate wiki --strict
```

`validate` checks the structural rules of OKF: only the root `index.md` has frontmatter, `index.md` and `log.md` are reserved, every concept has a `type`, and links stay inside the bundle. Problems are warnings by default; `--strict` makes them fail, which is what you want in CI.

### 3. Have a person review it

Content written by an agent or a tool stays `unverified` until a person reviews it and records the review in the concept, under their own id:

```yaml
verified:
  - by: "human:ada"
    at: "2026-07-01T09:00:00Z"
```

A review only counts if it is not older than the concept's `generated.at`, so a change in meaning needs a new review. This is the step that copied files never get.

### 4. Publish it to an OCI registry

okfpm publishes a bundle as an OCI artifact, so it can live in the registry you already use for container images: GitHub Container Registry, Docker Hub, Google Artifact Registry, Amazon ECR, Azure Container Registry or a self-hosted registry.

```sh
okfpm push wiki ghcr.io/acme/wiki:1.4.0 --require-reviewed
```

`push` validates the bundle, packs it and uploads it. With `--require-reviewed`, it refuses a bundle while any concept lacks a current review by a person, so unreviewed knowledge never reaches the registry. Use semantic versions as tags, so consumers can depend on ranges.

Archives are deterministic: the same content always gives the same digest. That makes a version immutable in practice. Never republish `1.4.0` with different content; publish `1.4.1` instead. [Publish OKF bundles to GHCR, Docker Hub or ECR](../../guides/publishing/) explains credentials for each registry and includes a GitHub Actions workflow that publishes on every tag.

### 5. Install it in every repository that needs it

In each consumer repository:

```sh
okfpm init
okfpm add ghcr.io/acme/wiki:^1.4
```

okfpm resolves the highest release that satisfies `^1.4`, downloads the bundle into `.okf/wiki/` and pins the exact artifact in `.okf/okfpm.lock`. Commit the project files:

```sh
git add .okf AGENTS.md CLAUDE.md
git commit -m "chore: consume the acme wiki"
```

Only the manifest, the lock file, the generated `.okf/index.md` and `.okf/.gitignore` are versioned. The bundle itself is ignored by git, because its source of truth is the registry, exactly like `node_modules`.

### 6. Lock it in CI

After a clone, and in every CI job, install exactly what the lock pins and check that nobody changed it:

```yaml title=".github/workflows/knowledge.yml"
- run: npx okfpm install --frozen-lockfile
- run: npx okfpm verify
```

`--frozen-lockfile` fails if the lock is out of date, and `verify` fails if a bundle is missing or was edited locally, listing the files that changed.

### 7. Update on your own schedule

```sh
okfpm outdated
okfpm update
```

`outdated` shows, for every bundle, the pinned version, the version `update` would install within the range, and the newest release, even when it is outside the range. `update` installs the newest allowed versions and rewrites the lock. A change to the knowledge reaches each repository as a reviewable diff of the lock file, not as a silent edit.

## What your agents get

Installing a bundle is only useful if agents find it and read it correctly. okfpm takes care of both:

- **One entry point.** `.okf/index.md` lists every installed bundle and every bundle the repository writes itself, so an agent starts from a single file.
- **Instructions in the files agents already read.** The okfpm block in `AGENTS.md` and `CLAUDE.md` tells agents how to navigate the bundles and asks them to report the trust tier, status and freshness of every concept they rely on. Other agents can get the same block in their own instructions file.
- **Read-only knowledge.** Installed bundles are not meant to be edited in place. A fix belongs in the repository that publishes the bundle, and `okfpm install --force` restores a modified copy.

If your team uses Claude Code, the [okfpm plugin](../../guides/claude-code/) enforces that last point: it refuses edits inside installed bundles, installs the locked bundles when a session starts, and checks them with `verify` when the agent stops.

## Common mistakes

- **Editing an installed bundle.** The change disappears on the next install and never reaches the other repositories. Fix the source and publish a new version.
- **Republishing a version.** Consumers pinned to `1.4.0` expect its content never to change. A moved tag shows up as an update in `outdated`, but a new version is clearer.
- **Depending on a pre-release with a range.** Ranges such as `^1.0` ignore pre-releases. To try `1.0.0-rc.0`, add that exact tag.
- **Publishing without a review.** Without `--require-reviewed`, nothing stops a draft written by an agent from reaching every repository. Turn it on in the publishing workflow.
- **Skipping `verify` in CI.** Without it, a local edit to an installed bundle goes unnoticed until an agent acts on it.

## Frequently asked questions

### Do I need a new registry to publish knowledge?

No. Any OCI registry works, including the one you already use for container images. Bundles are published as OCI artifacts next to your images.

### Is this only for Claude Code?

No. The bundles are plain Markdown and the instructions go into `AGENTS.md`, which many agents read. The Claude Code plugin adds protection on top, but the CLI knows nothing about any particular agent.

### What does the lock file guarantee?

That every clone and every CI job installs exactly the same content, identified by its digest, and that `verify` notices any local change. It does not tell you who wrote that content or whether it is correct: that is what the review step and the `verified` records are for.

### Can a repository consume bundles and write its own?

Yes. The same `.okf/okfpm.yaml` lists the bundles it installs under `bundles` and the ones it writes under `authored`, and agents get the rules for both.

## About the author

Antonio Márquez Pérez is the founder of [Jump to the Cloud](https://github.com/JumpToTheCloud) and has worked with AWS for more than nine years. He holds the AWS Certified Solutions Architect – Professional and DevOps Engineer – Professional certifications, and builds platforms on AWS and Kubernetes with infrastructure as code: Terraform, AWS CDK and cdk8s, delivered with GitHub Actions. He created okfpm to give the agents of his own repositories shared, reviewed knowledge.

Find him on [LinkedIn](https://www.linkedin.com/in/antonio1980/) and see his certifications on [Credly](https://www.credly.com/users/antonio-marquez-perez).

## Next steps

- [Install the okfpm CLI](../../getting-started/install/)
- [Consume your first bundle](../../getting-started/consume-a-bundle/)
- [Write an OKF bundle for your repository](../../guides/writing-bundles/)
- [Publish OKF bundles to GHCR, Docker Hub or ECR](../../guides/publishing/)
