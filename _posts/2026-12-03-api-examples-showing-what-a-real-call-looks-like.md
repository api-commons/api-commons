---
layout: post
title: "API Examples: Showing What a Real Call Looks Like"
date: 2026-12-03
tags:
  - API Commons
  - API Examples
  - Samples
  - Testing
image: /assets/images/blog/api-examples-showing-what-a-real-call-looks-like.png
---

[API Examples](https://apicommons.org/common/api-examples/) are machine-readable request and response examples for an API's operations. API Commons describes them as useful for docs, mocks and tests, and that covers most of why they matter. A schema tells you the shape a request is allowed to take. An example shows you one that actually works.

The problem is a familiar one. You open the reference documentation, read the schema for an endpoint, and still don't know what to send. Which fields are really required? What does a date look like? What comes back when it works, and what comes back when it doesn't? Most developers answer these questions by copying an example, and when there isn't one they guess, or they go find someone else's code. Publishing examples as their own artifact, at a URL, means the answer is there before anyone has to ask.

## What it looks like

In an APIs.json file, a set of examples is listed as a property of the API it belongs to:

```yaml
- type: ApiExamples
  url: https://developers.example.com/api-examples
```

The examples themselves usually live alongside the API's machine-readable contract. They can be a folder of request and response files in the API's repository, or they can be embedded in the OpenAPI document itself, which has an [Example Object](https://spec.openapis.org/oas/v3.1.0.html#example-object) for exactly this. The property in APIs.json is how you point someone at them directly, wherever they are kept.

I'll be honest about where this element sits. It overlaps a lot with the [OpenAPI](https://apicommons.org/common/openapi/) element, because a good OpenAPI document already carries examples. I searched the apis.io catalog today for providers that publish `ApiExamples` as their own property type, and I didn't find one I could point to. So this is a property that's rarely published on its own, even though examples are everywhere inside other documents. That's worth knowing before you add it.

## Why it matters

For consumers, examples are the fastest path from reading to doing. A working request you can paste into a terminal beats a page of field descriptions. Examples also show the things schemas leave out: realistic values, which optional fields people actually send, and what an error response really contains.

For tooling, examples are fuel. Mock servers such as [Prism](https://github.com/stoplightio/prism), which builds mock servers and does contract testing from OpenAPI documents, can return your examples as responses, so consumers can build against an API before they have access to it. Test suites can replay example requests and check the responses still match.

For agents, examples matter even more. An agent reading an API is trying to work out how to make a correct call with no one to ask. A schema gives it the rules. An example gives it a pattern to follow, and that pattern is often what decides whether the first call succeeds.

## Getting it right

- **Make them real.** Examples should come from requests and responses that actually work against the API, not values someone typed by hand two versions ago. Generate or check them in your build so they can't drift.
- **Cover the unhappy paths.** Include at least one error response per operation. The 400 and 404 bodies are what people need most and find least.
- **Keep them with the contract.** If you already publish OpenAPI, put examples in it. Only list a separate `ApiExamples` property when the examples live somewhere of their own, like a collection or a folder of files.
- **Keep secrets out.** Use obviously fake keys, IDs and personal data. Examples get copied everywhere.

You can read the element definition at [apicommons.org/common/api-examples](https://apicommons.org/common/api-examples/). If you think it's described wrong, or should be folded into another element, suggest a change at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
