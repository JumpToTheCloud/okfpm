---
title: "OKF vs RAG: when a folder of Markdown beats a vector database"
description: "OKF vs RAG for AI agents: what each one is, where each fails, a table to choose, and how to use the Open Knowledge Format and retrieval together."
date: 2026-12-27
authors:
  - name: Antonio Márquez Pérez
    title: Founder of Jump to the Cloud · AWS Certified Solutions Architect – Professional
    picture: /authors/antonio-marquez-perez.jpg
    url: https://github.com/antonio-marquez-perez
tags:
  - okf
  - ai-agents
  - rag
cover:
  alt: "OKF vs RAG: curated knowledge in a folder of Markdown, or similar text from a vector database."
  image: ../../../assets/blog/okf-vs-rag.png
head:
  - tag: meta
    attrs:
      property: og:image
      content: https://okfpm.dev/og/okf-vs-rag.png
  - tag: meta
    attrs:
      property: og:image:alt
      content: "OKF vs RAG: curated knowledge in a folder of Markdown, or similar text from a vector database."
  - tag: meta
    attrs:
      name: twitter:image
      content: https://okfpm.dev/og/okf-vs-rag.png
  - tag: meta
    attrs:
      property: article:published_time
      content: "2026-12-27T00:00:00Z"
excerpt: Both give an AI agent context it does not have, so they are often compared as rivals. They answer different questions. This is what the Open Knowledge Format and retrieval-augmented generation are each good at, where each one fails, and how to use them together.
---

:::note[In short]
OKF and RAG are not rivals. Retrieval-augmented generation (RAG) is a technique: it finds the text most similar to a question and adds it to the prompt. The Open Knowledge Format (OKF) is a file format: it describes curated knowledge as linked Markdown files that record where each claim comes from and who reviewed it. Use OKF for the knowledge your agents must get right, RAG for large collections nobody will curate, and both when a curated bundle grows too big to read whole.
:::

Ask how to give an AI agent knowledge it was not trained on, and for the last few years the answer has been RAG: split your documents into chunks, turn them into embeddings, store them in a vector database and retrieve the closest ones for every question. Then the [Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format) appeared, a folder of Markdown files that agents read directly, and the question became "OKF or RAG?", or even "does OKF replace RAG?".

It does not, and framing them as alternatives hides what each one is for. This article explains the difference, where each one breaks down, and how they fit together.

## Two answers to two different questions

The confusion comes from the fact that both end in the same place: text in front of a model. They get there by answering different questions.

**RAG answers: which text looks like this question?** It is a retrieval technique. It does not care what the text is, who wrote it or whether it is still true. It measures similarity and returns the closest chunks. That is its strength: it works on any pile of text, without anyone organizing it first.

**OKF answers: what do we know, how does it fit together, and who stands behind it?** It is a format for knowledge, not a retrieval technique. A bundle is a directory of Markdown files with YAML frontmatter. Each concept, a file with a `type` such as a `Playbook`, a `Metric` or a `Decision`, is written on purpose, linked to related concepts and indexed from a root `index.md`. In the words of its specification, "People write it, agents generate it, organizations exchange it, and people and agents consume it."

The specification itself says nothing about embeddings, vector search or context windows. One of its explicit non-goals is to "prescribe storage, serving, or query infrastructure". It defines what the knowledge looks like, and leaves how to search it to whoever consumes it, which can include a search index.

## Where RAG falls short with curated knowledge

RAG shines on volume. It struggles with exactly the knowledge an agent must not get wrong: runbooks, policies, metric definitions, architectural decisions.

- **Freshness is the last index.** A retrieved chunk is only as current as the last time the documents were indexed. When a procedure changes, the old chunk keeps answering until someone indexes again.
- **Chunks lose their context.** Splitting a document cuts a procedure from its prerequisites, a definition from its exceptions, a step from the warning two paragraphs above it. The model sees fragments.
- **Similar is not correct.** The closest chunk to a question can be an outdated draft, a discussion that was rejected, or a page about a different system with the same vocabulary. Similarity cannot tell them apart.
- **A draft weighs the same as a reviewed procedure.** A vector store does not know who wrote a chunk, when, or whether a person checked it. Everything retrieved arrives with the same authority.

None of this is a flaw of RAG. It is a retrieval technique, and retrieval is not curation.

## Where OKF falls short

OKF has the opposite profile. It asks for work up front, and that work does not scale to everything.

- **Someone has to write it.** A concept is a deliberate piece of knowledge with a type, a description and its sources. That is worth it for the hundred things your agents must get right, not for ten years of support tickets.
- **It is not a search engine.** An agent navigates a bundle from `index.md`, following links, which the specification calls progressive disclosure: "a human or an agent can see what is available before they open individual documents." That works well for a curated body of knowledge. It is not how you search millions of documents.
- **It does not replace your other sources.** PDFs, research papers, chat history and tickets stay where they are. OKF is for what you distil from them, not a container for all of them.

## What OKF adds that retrieval cannot

The reason to curate knowledge in OKF is the record that comes with each concept, defined in the [specification](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md):

- **`sources`** lists where each claim comes from.
- **`generated`** records which tool or person wrote the concept and when its content last changed.
- **`verified`** records who confirmed it. From those events, a concept is `unverified`, `machine-confirmed` or `human-reviewed`, and only reviews at or after the last change count.
- **`status`** marks a concept as `draft` or `deprecated`, and `superseded_by` points to what replaces it.
- **`stale_after`** says when a concept should be checked again.

With that record, an agent can do what a retriever cannot: prefer a reviewed procedure over a draft, ignore a deprecated decision and follow its replacement, and tell the user that the metric it is quoting has not been checked since its definition changed.

## OKF or RAG: how to choose

| Your knowledge | Better fit | Why |
|---|---|---|
| Runbooks, policies, conventions, decisions | OKF | Small, critical, must be reviewed and kept current |
| Metric definitions and how to compute them | OKF | One correct definition, with sources and reviews |
| Product docs that agents must follow exactly | OKF | Structure and links matter more than similarity |
| Support tickets, chat history, incident archives | RAG | Large, unstructured, nobody will curate it |
| PDFs, papers, contracts, manuals | RAG | Volume, and the text is already written |
| A curated bundle that no longer fits in the context | Both | OKF keeps it trustworthy, retrieval finds the right part |

A simple test: if a wrong answer from this knowledge would make an agent do the wrong thing with confidence, it deserves to be curated. If it is reference material to search through, retrieve it.

## Use them together

The most useful setups combine both. OKF holds the knowledge you vouch for; RAG searches what you do not curate, and can also search inside your bundles once they grow.

Because a bundle is plain Markdown with frontmatter, you can index it like any other document, and keep the frontmatter as metadata on every chunk. A retriever can then filter or rank by `status`, skip `deprecated` concepts, prefer `human-reviewed` ones, or tell the model which tier each chunk has. The curation survives retrieval instead of being flattened by it.

The order matters, though. Retrieval can only preserve trust that the knowledge already carries. Curate first, then search.

## Keeping curated knowledge curated

OKF defines what a trustworthy concept looks like. It does not define how a bundle moves between the repository that writes it and the repositories whose agents read it, or what stops an unreviewed draft from getting there. That is the gap [okfpm](../../) fills:

- Bundles are published with a semantic version to any OCI registry, and every consumer pins the exact content in a lock file, so freshness is a reviewable update, not a re-index nobody remembers.
- `okfpm push --require-reviewed` refuses to publish while any concept lacks a current review by a person.
- `okfpm verify` checks that the copy your agents read is exactly what was published.

[Why you need to validate OKF bundles before agents read them](../why-validate-okf-bundles/) and [How to share knowledge for AI agents across repositories](../share-okf-bundles-across-repositories/) cover those steps in detail.

## Frequently asked questions

### Does OKF replace RAG?

No. OKF is a format for curated knowledge and RAG is a technique for retrieving text. You can use either alone, or index an OKF bundle with RAG.

### Is OKF better than RAG?

For knowledge that has to be correct, reviewed and current, a curated OKF bundle gives agents signals that a vector store does not: sources, reviews, status and freshness. For large collections nobody will curate, RAG is the practical choice.

### Can I put an OKF bundle in a vector database?

Yes. A bundle is Markdown with YAML frontmatter, so any RAG pipeline can index it. Keep the frontmatter as chunk metadata, so retrieval can filter out deprecated concepts and tell the model how much to trust each one.

### Do agents need special tooling to read OKF?

No. Any agent that can read files can follow `index.md` and its links. Tooling helps around it: validating bundles, installing them in other repositories and checking that nobody edited them.

### What is OKF in RAG?

OKF can be the curated source a RAG pipeline indexes. Instead of retrieving from whatever documents exist, the pipeline retrieves from concepts that record their sources, status and reviews, and passes those signals to the model.
