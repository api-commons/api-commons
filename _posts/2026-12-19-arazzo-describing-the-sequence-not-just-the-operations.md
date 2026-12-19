---
layout: post
title: "Arazzo: Describing the Sequence, Not Just the Operations"
date: 2026-12-19
tags:
  - API Commons
  - Arazzo
  - Workflow
  - Orchestration
image: /assets/images/blog/arazzo-describing-the-sequence-not-just-the-operations.png
---

An OpenAPI description tells you everything an API can do, one operation at a time. It tells you what a request looks like, what comes back, and what can go wrong. What it does not tell you is the order things have to happen in to actually get something done. Create the customer, then attach the payment method, then create the subscription, passing an identifier from each response into the next request. That knowledge usually lives in a getting-started guide, a blog post, or the head of the developer who figured it out last quarter.

Arazzo is the specification for writing that sequence down. The API Commons element describes it as a deterministic, multi-step workflow that chains API calls into a complete job-to-be-done. Where OpenAPI describes the operations, Arazzo describes the sequence. It is stewarded by the OpenAPI Initiative, and the current version of [the Arazzo Specification](https://spec.openapis.org/arazzo/latest.html) is 1.1.0, developed in the open at [OAI/Arazzo-Specification](https://github.com/OAI/Arazzo-Specification).

## What it looks like

In an APIs.json index, an Arazzo document is listed as a property of the API it belongs to:

```yaml
- type: Arazzo
  url: https://developers.example.com/arazzo
```

The document itself is YAML or JSON. It points at one or more `sourceDescriptions` (usually the OpenAPI files the workflow uses), then defines `workflows`, each with a `workflowId`, a list of `steps` that reference operations by `operationId`, `successCriteria` that say what a good response looks like, and `outputs` that carry values forward into later steps. Workflows can declare `dependsOn` other workflows, and steps can say what to do `onFailure`. It usually sits right next to the OpenAPI it references, in the same repository or developer portal.

## Why it matters

For a human consumer, an Arazzo workflow is the getting-started guide made precise. Instead of reading prose and guessing which field from the first response goes into the second request, you can read it directly — or hand it to tooling that will run it, test it, or generate documentation from it. The integration knowledge stops being tribal.

For an agent, the case is stronger. An agent handed a large OpenAPI has hundreds of operations and no idea which ones belong together. It will guess, and the guesses are where things go wrong. An Arazzo workflow tells the agent the intended path: these calls, in this order, with these values passed between them, and this is what success looks like at each step. That is the difference between an agent improvising against your API and an agent following the route you designed. It is also why the element is marked machine-readable — it is meant to be consumed by software, not just read.

For the provider, writing workflows is a useful forcing function. If a common job takes eleven steps and three of them exist only to look something up, that shows up immediately on the page.

## Getting it right

- **Start with the jobs people actually do.** Two or three workflows that cover your most common integrations are worth more than an exhaustive set nobody maintains. Your support tickets and getting-started guide already tell you which ones.
- **Keep it pointed at a real OpenAPI.** Arazzo references operations by `operationId` through its `sourceDescriptions`. If your OpenAPI lacks stable operation IDs, fix that first, or the workflow will break every time the spec is regenerated.
- **Say what success means.** `successCriteria` and `outputs` are what make a workflow deterministic rather than a list of calls. Without them it is just a numbered list.
- **Publish it where it can be found.** List it in your APIs.json alongside the OpenAPI, so anyone — or anything — that discovers the API also discovers how to use it.

Honestly, Arazzo is still young and rarely published compared with OpenAPI. Most providers that have workflows written down have them in prose. That is the gap this element exists to close, and it overlaps naturally with the OpenAPI element it depends on — one describes the parts, the other the assembly.

The element page is at [apicommons.org/common/arazzo](https://apicommons.org/common/arazzo/). If the definition is missing something, or you publish Arazzo workflows and want to say how it has gone, suggest changes at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
