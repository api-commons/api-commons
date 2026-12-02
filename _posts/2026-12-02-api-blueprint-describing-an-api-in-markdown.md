---
layout: post
title: "API Blueprint: Describing an API in Markdown, and What to Do With One Today"
date: 2026-12-02
tags:
  - API Commons
  - API Blueprint
  - Blueprint
  - Markdown
  - Contract
image: /assets/images/blog/api-blueprint-describing-an-api-in-markdown.png
---

[API Blueprint](https://apicommons.org/common/api-blueprint/) is an API description format written in Markdown. You write your resources, actions, requests and responses as headings, lists and code blocks instead of a big block of JSON or YAML. A person can read the result in a text editor or on a rendered page, and tools can still parse it. API Commons describes it as human-friendly and still used by some documentation and mock toolchains. That's a fair way to put it.

The problem it solved was real. Early machine-readable API descriptions were hard to write by hand and hard to review. API Blueprint let the people who knew the API best, often the ones writing the docs, produce a contract that was also a document. You could design an API in prose, mock it and test against it, all from the same file.

I want to be honest about where it stands. The main repositories behind it are archived on GitHub: the [API Blueprint specification repository](https://github.com/apiaryio/api-blueprint), [Drafter](https://github.com/apiaryio/drafter) (the parser) and [Dredd](https://github.com/apiaryio/dredd) (the HTTP API testing tool that worked with it). The [specification](https://apiblueprint.org/documentation/specification.html) is still online at [apiblueprint.org](https://apiblueprint.org/). Most new work has moved to OpenAPI. But API Blueprint documents are still out there, and if you have one, it's still a contract worth pointing to.

## What it looks like

In an APIs.json file, an API Blueprint document is listed as a property of the API it describes:

```yaml
- type: Blueprint
  url: https://developers.example.com/api-blueprint
```

The document itself usually lives in the API's code repository or next to the developer portal. The URL should go straight to the raw file, not to a page that renders it.

## Why it matters

For consumers, a contract is a contract. If an API Blueprint file is the only description of an API, it's far more useful than nothing. It tells you the resources, methods, parameters and example payloads, and you can read it straight through without any tools at all.

For agents reading an API, the type label is the important part. An agent or crawler that finds `type: Blueprint` knows it's looking at a Markdown-based description, not OpenAPI. It can then choose to parse the file, convert it or read it as text. Language models handle Markdown well, so an agent can still read an API Blueprint file when no dedicated parser is available. Without the property, the file is just another link nobody knows how to treat.

It also helps the people who look after a catalog. Knowing which APIs are still described only in API Blueprint shows you where a migration might be worth doing.

## Getting it right

- **Label it honestly.** Use the `Blueprint` type for API Blueprint files. Don't list one as `OpenAPI`, and don't list a rendered HTML page as the contract.
- **Keep it current, or remove it.** A stale description is worse than none. If the API has moved on and the Blueprint hasn't, update the file or take the property out.
- **Think about publishing OpenAPI alongside it.** With the main tools archived, you could convert to OpenAPI and list both properties while you move over. Consumers and agents get the format most current tools expect, and nobody who relies on the original gets broken.
- **Point at the raw file.** A stable URL that returns the source file is what makes the property useful to machines.

API Blueprint is a good example of something the commons should keep recording even though it's no longer the newest option. APIs live a long time, and so do their contracts. You can read the element at [apicommons.org/common/api-blueprint](https://apicommons.org/common/api-blueprint/). If you think the definition or the example should change, suggest it at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
