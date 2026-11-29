# How Anthropic’s Knowledge Wiki Turns Documents into Answers

*November 29, 2026 · Meng Yang*

*An illustrated look at five steps that turn scattered files into a source-backed knowledge base for AI agents.*

An AI agent can search documents every time someone asks a question. But what if many questions depend on the **same set of documents**?

Anthropic’s [Knowledge Wiki quickstart](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki) explores a different approach: read the documents, build a connected knowledge base, and let agents answer questions from that wiki—with sources attached to their claims.

The workflow separates **building knowledge** from **using knowledge**.

![How Anthropic builds and queries a knowledge wiki: parallel extraction, resolution, analysis, organization, read-only answers, and repeated ingestion](../../assets/images/knowledge-wiki-workflow.png)

*Figure: A visual explanation of Anthropic’s Knowledge Wiki quickstart, based on its public implementation. This is an independent diagram, not an official Anthropic illustration.*

## Five steps, in plain English

The diagram has four steps at **build time** and one step at **question time**.

### 1. Extract — collect claims and sources

Multiple extractors read batches of documents in parallel. They identify useful facts, questions, and source references. Each claim needs a trail back to the material it came from.

### 2. Resolve — investigate what does not fit

Documents may disagree or leave important gaps. A resolver compares the extracted notes and investigates those issues. If the answer is genuinely missing, the system should say so rather than invent it.

### 3. Analyze — check the evidence

Analyzers check the draft wiki entries against the source documents. This step matters because a polished summary can still be wrong or omit an important qualification.

### 4. Organize — turn notes into a wiki

An organizer consolidates the checked material into linked Markdown pages. Related facts become easier to find. Different figures, dates, or competing claims should remain distinguishable rather than being merged into one confident answer.

### 5. Answer — read, cite, and explain

When someone asks a question, an agent opens the prepared wiki **read-only**. It finds relevant pages, answers the question, and points to the supporting sources. It should also make missing or uncertain evidence clear.

## Why the wiki needs to keep evolving

A knowledge base is useful only while it reflects the documents people depend on.

When new documents arrive, the build workflow can run again: extract new information, compare it with what is already known, check it, and update the linked pages. The wiki can retain the history of what changed and where each claim came from.

That does **not** mean the wiki automatically updates itself after every question. New sources still need an ingestion and review process. The diagram’s continuous-ingestion loop illustrates how that process can be repeated over time.

## A simple example

Imagine a support team has two documents: an older policy says refunds are available within seven days; a newer policy says fourteen days.

A basic search might surface either document. A useful knowledge wiki would keep the **source, date, and relationship** between the two policies visible. If the newer rule replaced the older one, an agent can explain that. If the documents conflict without a clear resolution, it should show the uncertainty.

*This is a fictional example to illustrate the design pattern, not a result from Anthropic’s demonstration.*

## What this means for Agentic UX

For designers, the interesting part is not just faster retrieval. It is how an agent earns trust when it uses stored knowledge.

People need to be able to answer four questions:

- **Where did this come from?** Show the source behind important claims.
- **Is it current?** Show dates and make outdated information visible.
- **What is uncertain?** Preserve disagreements and missing evidence.
- **How does it improve?** Make updates reviewable, rather than silently changing answers.

A wiki-first approach makes particular sense when agents answer repeated questions about a **relatively stable collection of documents**. There is a tradeoff: preparing and maintaining the wiki takes work, and errors made during extraction can carry into later answers. Good source checking and update rules are essential.

**The design lesson:** A trustworthy agent should do more than provide an answer. It should help people understand *why that answer can be trusted—and when it cannot*.

## Source and further reading

- [Anthropic — Managed Agents: Knowledge Wiki quickstart](https://github.com/anthropics/claude-quickstarts/blob/main/managed-agents/knowledge-wiki/README.md). The primary source for the build stages, read-only queries, provenance, and conflict handling.
- [Anthropic — Managed Agents quickstarts](https://github.com/anthropics/claude-quickstarts/blob/main/managed-agents/README.md). Context for the dynamic workflow and its example.

*This article is an independent explanation of Anthropic’s public quickstart. The UX takeaways are the author’s interpretation, not claims that Anthropic has validated a universal design pattern.*
