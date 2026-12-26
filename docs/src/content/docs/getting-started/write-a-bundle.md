---
title: Write your own bundle
description: Keep your repository's own OKF bundle next to its code and validate it.
sidebar:
  order: 3
---

A repository can also write its own OKF knowledge, whether or not it installs bundles from others. A bundle you write lives in its own directory, such as `wiki/`, under version control.

## 1. Declare the bundle

```sh
okfpm init --author wiki
```

okfpm lists `wiki` under `authored` in `.okf/okfpm.yaml`, creates a minimal `wiki/index.md` and adds the rules to write the bundle to the okfpm block of `AGENTS.md` and `CLAUDE.md`.

```markdown title="wiki/index.md"
---
okf_version: "0.3"
title: "Wiki"
description: "OKF knowledge written in wiki/."
---
# Wiki
```

## 2. Write a concept

A Markdown file with a `type` in its frontmatter is a concept. Besides its `type`, `title`, `description` and `tags`, it records where its content comes from in `sources`, cited with footnotes whose label is a source `id`, and who wrote it and when in `generated`:

```markdown title="wiki/restart-the-api.md"
---
type: Playbook
title: Restart the API
description: Restart the API without dropping requests.
tags: [operations]
sources:
  - id: deploy-guide
    resource: https://github.com/acme/api/blob/main/docs/deploy.md
    title: API deployment guide
generated:
  by: "human:ada"
  at: "2026-12-26T10:00:00Z"
---
# Restart the API

Drain the instance first, then restart it.[^deploy-guide]

[^deploy-guide]: From the drain and restart steps of the API deployment guide.
```

A person who writes a concept by hand records `human:<id>` in `generated.by`; an agent records its tool and model, such as `claude-code/claude-opus-5-5`.

## 3. Link it from the index

Agents enter a bundle through its `index.md` and follow its links, so a concept that no index links to is easy to miss. Add an entry for it:

```markdown title="wiki/index.md"
---
okf_version: "0.3"
title: "Wiki"
description: "OKF knowledge written in wiki/."
---
# Wiki

* [Restart the API](restart-the-api.md) - Restart the API without dropping requests.
```

## 4. Validate it

```sh
okfpm validate wiki --strict
```

```text
The bundle is valid: 1 concept(s).
1 concept(s) have no current verification by a "human:" actor, so --require-reviewed refuses the bundle:
  restart-the-api.md: unverified
```

Without `--strict`, problems are warnings. Run it after every change, in CI too. The concept is `unverified` until a person reviews it: see [Review before publishing](../../guides/writing-bundles/#review-before-publishing).

Publishing is optional: a bundle can stay local forever. When you want to share it, [publish it to a registry](../../guides/publishing/).
