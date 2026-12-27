---
title: Why you need to validate OKF bundles before agents read them
description: "Knowledge for AI agents fails silently. Why validating Open Knowledge Format (OKF) bundles matters: broken links, structure, unreviewed drafts and drift."
date: 2026-12-27
authors:
  - name: Antonio Márquez Pérez
    title: Founder of Jump to the Cloud · AWS Certified Solutions Architect – Professional
    picture: /authors/antonio-marquez-perez.jpg
    url: https://github.com/antonio-marquez-perez
tags:
  - okf
  - ai-agents
  - cli
cover:
  alt: "Why validate OKF bundles: knowledge for AI agents fails silently."
  image: ../../../assets/blog/why-validate-okf-bundles.png
head:
  - tag: meta
    attrs:
      property: og:image
      content: https://okfpm.dev/og/why-validate-okf-bundles.png
  - tag: meta
    attrs:
      property: og:image:alt
      content: "Why validate OKF bundles: knowledge for AI agents fails silently."
  - tag: meta
    attrs:
      name: twitter:image
      content: https://okfpm.dev/og/why-validate-okf-bundles.png
  - tag: meta
    attrs:
      property: article:published_time
      content: "2026-12-27T00:00:00Z"
excerpt: Code that is wrong fails to compile or fails a test. Knowledge that is wrong renders perfectly, and an agent acts on it. This is why an Open Knowledge Format bundle needs the same checks we already give code, and where those checks belong.
---

:::note[In short]
Knowledge for AI agents fails silently: a broken link, a misplaced frontmatter or an unreviewed draft still renders as clean Markdown, and an agent acts on it with full confidence. Validating an Open Knowledge Format (OKF) bundle turns those silent failures into errors you see before an agent does, in the same places you already check code: while you write, on every pull request, before you publish and after you install.
:::

Nobody merges code that does not compile. Over the years, we have surrounded code with checks that fail loudly: compilers, linters, type checkers, tests, required status checks on every pull request. When code is wrong, something turns red.

Knowledge has none of that by default. A folder of Markdown always renders. A link to a file that was renamed last month is still a nice blue link. A runbook that an agent wrote an hour ago looks exactly like one a senior engineer reviewed last week. For years that was tolerable, because the readers were people, and people notice when something looks off, ask a colleague or skip a step that makes no sense.

AI agents do not. They act on what they read. Once agents read your runbooks, conventions and decisions, a mistake in the knowledge is no longer a typo: it is an instruction.

## Knowledge fails silently

An [Open Knowledge Format (OKF)](../../concepts/okf-bundles/) bundle is a directory of Markdown files with YAML frontmatter: a root `index.md` that describes the bundle, and concepts, files with a `type` such as a `Playbook`, a `Metric` or a `Decision`. That simplicity is its strength, and also why it breaks without anyone noticing. Four failures show up again and again.

### Missing knowledge looks like no knowledge

A playbook says "follow the escalation policy" and links to a file that was renamed. A person clicks, gets a 404 and asks. An agent that cannot find the policy may stop, or it may carry on without it and fill the gap with something plausible, without telling anyone the policy was missing.

Links that leave the bundle are worse, because they work where the bundle is written. A link such as `../../ops/escalation.md` resolves fine in the repository that owns the bundle, and points to nothing once the bundle is installed in another repository. The author never sees the problem; every consumer does.

### Structure is what agents navigate

Agents do not read a bundle like a book. They start from `index.md`, follow its links and decide what each file is from its frontmatter: a file with a `type` is a concept, `index.md` and `log.md` are reserved, and only the root `index.md` describes the bundle. That structure is the contract between whoever writes the bundle and every tool and agent that reads it.

Small mistakes break that contract without any visible symptom. YAML that does not parse leaves a file that a reader following the specification cannot classify. Frontmatter added to a nested `index.md` breaks the rule that only the root `index.md` describes the bundle. `okf_version: 0.3` without quotes is a number for YAML, not the version string the specification expects. Each one renders exactly like a correct file.

### A draft looks exactly like a reviewed procedure

More and more knowledge is written by agents. That is useful, and it raises a question Markdown cannot answer by itself: has a person checked this?

OKF answers it with provenance in the frontmatter of each concept. `sources` says where a claim comes from, `generated` says which tool wrote it and when, and `verified` records who confirmed it. From those fields, a concept is `unverified`, `machine-confirmed` or `human-reviewed`, and a review only counts if it is not older than the last time the concept was generated, so a rewrite needs a new review.

That record is only worth something if something checks it. Otherwise, a draft an agent wrote this morning reaches every repository with the same weight as a procedure the team has followed for a year.

### Copies drift after they leave the repository

Once a bundle is installed in other repositories, it can be edited there: a quick fix to a runbook in one repository, made by a person or by an agent. The fix never reaches the source, the next install silently undoes it, and in the meantime that repository's agents read a version nobody reviewed. We covered this failure in detail in [How to share knowledge for AI agents across repositories](../share-okf-bundles-across-repositories/).

## What validation checks, and what it does not

Validating a bundle means checking, from the files alone, what can be checked without understanding the content:

- **Structure:** frontmatter that parses, reserved files, a `type` on every concept, quoted metadata in the root `index.md`.
- **Links:** every relative link points to a file inside the bundle.
- **Trust:** every concept has a current review by a person, when you require it.
- **Integrity:** an installed bundle is still exactly what was published.

What validation does not check is whether the runbook is right. That is what the review is for. It is the same split as with code: the type checker does not tell you whether the feature is a good idea, but nobody would review a pull request that does not compile. Validation removes the mechanical mistakes, so the person reviewing the bundle spends their time on its meaning.

## Where validation belongs

A check only helps if it runs where the mistake happens. For knowledge, that is four moments, the same ones we already use for code:

| When | What it catches | With okfpm |
|---|---|---|
| While you write | Broken links and structure, as warnings that do not block you | `okfpm validate` |
| On every pull request | The same problems, now as errors in a required check | `okfpm validate --strict` |
| Before you publish | Concepts that no person has reviewed | `okfpm push --require-reviewed` |
| After you install | Bundles that were edited or are missing in a consumer repository | `okfpm verify` |

The first two keep a broken bundle out of the main branch. The third keeps unreviewed knowledge out of the registry, so it never reaches other repositories. The fourth closes the loop where agents actually read the bundle. The [CLI reference](../../reference/cli/) has every option, and [Publish OKF bundles](../../guides/publishing/) has a workflow that validates and publishes on every tag.

## Why it only works with a standard format

You cannot validate what has no rules. A folder of arbitrary Markdown has no notion of a concept, a reviewed claim or a link that must stay inside it, so there is nothing to check beyond spelling and style. That is what a format like OKF adds: a small, shared definition of what a correct bundle is, which any tool can check and any agent can rely on.

It also means the version matters. OKF is young and has changed between v0.1, v0.2 and v0.3, and the community tools that validate it do not all follow the same version. A bundle that one validator accepts may fail another. Pick an OKF validator that follows the version your bundles declare in `okf_version`; okfpm follows v0.3.

## How we validate our own knowledge

This repository writes its own bundle, `knowledge/okfpm/`, a summary of the okfpm documentation for agents. It goes through every one of those checks:

- Every build validates it with `okfpm validate --strict`, so a broken link or a misplaced frontmatter fails the build like a failing test.
- Every pull request runs a required check that fails while any concept lacks a current review by a person, so unreviewed knowledge cannot be merged into `main`.
- Every release publishes it with `--require-reviewed` and signs it, so what reaches the registry is exactly what a person reviewed.

Agents write and update much of that bundle. The checks are what let us accept their help without accepting their mistakes.

## Frequently asked questions

### Isn't a Markdown linter enough?

A Markdown linter checks how a file is written: headings, lists, line length. It knows nothing about OKF: which files are concepts, which frontmatter belongs where, whether a link stays inside the bundle, or whether a person reviewed a claim. Use both if you like; they check different things.

### Does validation slow down writing?

It does not have to. Run it without `--strict` while you write, and problems are only warnings. Make it strict where it has to stop something: on pull requests and before publishing.

### Do I need okfpm to validate a bundle?

No. Any validator that follows your version of the specification will check structure and links. okfpm, an OKF CLI, adds what happens around validation: requiring human reviews before publishing, installing bundles in other repositories with a lock file and verifying them there. To try it, start with [Install the okfpm CLI](../../getting-started/install/).

### Does a valid bundle mean the knowledge is correct?

No. A valid bundle is well formed, its links resolve and, if you require it, every concept was reviewed by a person. Whether the content is right is still the job of that person.
