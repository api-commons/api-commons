---
layout: post
title: "A Backstage API Entity Puts Your API Where Your Own Developers Look"
date: 2026-12-21
tags:
  - API Commons
  - Backstage API
  - Backstage
  - Catalog
  - Internal
image: /assets/images/blog/backstage-api-entity.png
---

Most of the API Commons elements face outward. Documentation, terms of service, a status page, a pricing page — they are what a stranger needs before they integrate with you. The [Backstage API](https://apicommons.org/common/backstage-api/) element faces the other way. It is a Backstage catalog entity of the API kind, describing an API for an internal developer portal built on [Backstage](https://backstage.io/), the open source portal framework that came out of Spotify.

The problem it solves is an old one. Inside any organization of size, APIs multiply faster than anyone can keep track of them. Teams build the same thing twice because they could not find the first one. Nobody knows who owns the service that is throwing errors. The OpenAPI lives in one repository, the runbook in a wiki, and the owner in someone's memory. Backstage's software catalog is one answer to that, and the API entity is how an API gets a seat in it.

## What it looks like

In an APIs.json file, the element is a single property pointing at the entity:

```yaml
- type: BackstageApi
  url: https://developers.example.com/backstage-api
```

The thing it points at is a Backstage descriptor, usually a `catalog-info.yaml` that lives in the same repository as the code. According to the [Backstage descriptor format documentation](https://backstage.io/docs/features/software-catalog/descriptor-format/), an API entity uses `apiVersion: backstage.io/v1alpha1` and `kind: API`, and its `spec` requires a `type` (the well-known values are `openapi`, `asyncapi`, `graphql` and `grpc`), a `lifecycle` (`experimental`, `production` or `deprecated` are the common ones), an `owner`, and a `definition` holding the machine-readable contract itself.

## Why it matters

For the developers consuming an API inside your organization, the entity answers the three questions that otherwise cost a Slack thread: what is this, is it safe to build on, and who do I talk to. Lifecycle and owner are required fields, not optional niceties, which is the right call. An API with no named owner and no lifecycle state is an API nobody can responsibly depend on.

For agents, the value is similar and more pronounced. An agent working inside a company's tooling cannot ask around the hallway. It needs a structured place that says this API exists, here is its contract, it is in production, and this team owns it. A Backstage catalog gives it that, and pointing to the entity from APIs.json connects the internal portal to the same index that describes everything else about the API.

I will be honest about where this element is thin. It is internal by nature. Most Backstage instances sit behind single sign-on, so the URL in an APIs.json file will often be unreachable to anyone outside the company, and I could not point you to public providers publishing one today. It also overlaps with elements we already have: the `definition` inside the entity is the same OpenAPI, AsyncAPI or GraphQL contract that has its own property type. The Backstage entity is a wrapper that adds ownership and lifecycle — useful, but not a replacement for publishing the contract itself.

## Getting it right

- **Reference the contract, don't copy it.** Backstage supports `$text`, `$json` and `$yaml` substitutions, so the `definition` can pull in the OpenAPI from the file your build already produces instead of pasting in a copy that drifts.
- **Treat owner and lifecycle as real data.** Point `owner` at an actual team entity, and change `lifecycle` to `deprecated` when you mean it. Those two fields are what make the catalog worth trusting.
- **Agree on a type taxonomy.** Backstage accepts any `spec.type` value, and its own docs warn organizations to take care establishing a proper taxonomy. Stick to the well-known values where they fit.
- **Keep the descriptor next to the code.** A `catalog-info.yaml` in the API's repository gets reviewed with the changes it describes; one in a central spreadsheet does not.

If your APIs live in Backstage, add the property to your APIs.json and let the internal and external descriptions of your API point at each other. The element page is at [apicommons.org/common/backstage-api](https://apicommons.org/common/backstage-api/), and if you think the definition should change, suggest it at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
