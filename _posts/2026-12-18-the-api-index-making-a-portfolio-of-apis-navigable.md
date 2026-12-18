---
layout: post
title: "The API Index: Making a Portfolio of APIs Navigable"
date: 2026-12-18
tags:
  - API Commons
  - Index
  - Discovery
  - Catalog
image: /assets/images/blog/the-api-index-making-a-portfolio-of-apis-navigable.png
---

Most of the elements in API Commons describe one API: its OpenAPI, its rate limits, its terms of service. The Index is different. It describes the whole offering. The API Commons definition calls it "a discoverable catalog of APIs, packages, or related resources published by a provider — a single document that lists what exists and where to find it." It is what makes a portfolio of APIs navigable, rather than a pile of individual APIs you have to stumble across one at a time.

The problem it solves is an old one. Most providers with more than a couple of APIs spread them across a developer portal, a docs site, a GitHub org and a status page, and the only map is in the heads of the people who built it. A human can eventually click around and piece it together. A crawler or an agent usually can't. Without an index, the answer to "what APIs does this company have?" is a guess.

## What it looks like

In an APIs.json file, the index is a property that points at the catalog document:

```yaml
- type: Index
  url: https://developers.example.com/apis.json
```

The catalog itself usually lives at the root of a developer domain, and increasingly at a predictable address. RFC 9727 defines the `api-catalog` well-known URI, so a client can ask any domain for `/.well-known/api-catalog` and expect a list of the APIs published there. The default response shape is a Linkset (RFC 9264), served as `application/linkset+json`. APIs.json is the other common format, in JSON or YAML.

You can see both side by side on apis.io. As I checked today, `https://apis.io/.well-known/api-catalog` returns a linkset anchored at `https://apis.io/`, with `service-doc` links out to the search hub and the developer documentation, and `https://apis.io/apis.json` returns the APIs.json for the same site. One is the standards-track pointer; the other carries the richer description of each API and its properties.

## Why it matters

For consumers, an index is the difference between finding the one API you went looking for and seeing everything the provider offers. It's often where you discover that the provider has a webhook API, a sandbox, or a second product that solves the problem better than the one you started with.

For agents, it matters more. An agent reading an API doesn't browse. It needs one known place to start, and a document it can parse, that leads to every OpenAPI, every docs page and every policy. A well-known index gives it that entry point, without anyone having to hand it a list of URLs. Every other element in API Commons gets easier to find when there is an index pointing at it.

There is overlap to be honest about. An index can look a lot like a developer portal, and APIs.json itself is an index. The distinction is that the portal is for people reading, and the index is the machine-readable list behind it. You want both, and they should agree.

## Getting it right

- **Treat it as a publication boundary.** An index is also an attacker's first stop, because it lists your surface area for free. Only put intentionally public APIs in a public catalog. No staging, internal or partner-only entries.
- **Generate it, don't hand-maintain it.** A catalog written by hand drifts. APIs get added and never listed, or retired and still listed. Build it from your actual inventory and regenerate it whenever that inventory changes, then check in CI that every entry resolves.
- **Serve it where clients will look.** Publish `/.well-known/api-catalog` with the right media type, and link it from your portal and from the APIs.json `Index` property, so humans and machines both find the same thing.
- **Point outward from each entry.** Each API in the catalog should link to its machine-readable description (`service-desc`) and its documentation (`service-doc`), not just carry a name.

You can find the Index element, with its standards, media types and link relations, at [apicommons.org/common/api-index/](https://apicommons.org/common/api-index/). If you think the definition is missing something, or have a catalog worth pointing to, suggest changes at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
