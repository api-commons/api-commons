---
layout: post
title: "Eligibility Is the First Question an API Has to Answer"
date: 2027-01-01
tags:
  - API Commons
  - Eligibility
  - Legal
  - Onboarding
  - Availability
image: /assets/images/blog/eligibility-is-the-first-question-an-api-has-to-answer.png
---

Before anyone reads your reference docs, compares your plans or generates a client from your OpenAPI, there is a more basic question: am I even allowed to use this API? Which countries are served, and which are excluded? Can an individual developer sign up, or only a registered business? Are there uses the provider forbids outright? Is there a KYC or KYB check, or a person who has to approve the account before production keys are issued? Is there a minimum age?

Almost every provider answers these questions somewhere. The trouble is where. The answers are usually scattered across a terms of service page, an acceptable use policy, a signup form and a support article, written in legal prose and discovered late, often after someone has already built a prototype. The [Eligibility](https://apicommons.org/common/eligibility/) element in API Commons pulls those answers into one machine-readable place, read verbatim from the provider's own terms.

## What it looks like

In an APIs.json file, eligibility is a property with the type `Eligibility`, pointing at a small YAML document. Here is the example from the element's definition, for a fictional weather API:

```yaml
- name: Eligibility
  type: Eligibility
  description: The eligibility of the Example Weather API, harvested from its own page.
  url: eligibility/example-weather-api-eligibility.yml
  source_date: '2026-11-09'
  data:
    eligibility: 0.1.0
    provider: Example Weather API
    aid: example-weather-api
    url: https://weather.example.com/legal/api-terms
    source_date: '2026-11-09'
    x-apis-io-derivation:
      synthetic: false
      method: harvested
      read: '2026-11-09'
      tool: engine/business/harvest-business.py
      model: claude-haiku-4-5
    countries:
      served: []
      excluded:
      - KP
      - IR
      text: The API is not available to users located in North Korea or Iran.
    entity_types:
    - type: business
      text: The API is offered to businesses and individual developers.
    - type: developer
      text: The API is offered to businesses and individual developers.
    restricted_uses:
    - summary: Aviation safety decisions
      text: The API must not be used as the sole source of information for aviation safety decisions.
    verification:
      kyc: null
      kyb: false
      approval_required: true
      text: Commercial plans require approval by our team before production keys are issued.
    minimum_age:
      value: 18
      text: You must be at least 18 years old to create an account.
```

The document usually lives alongside the rest of the provider's machine-readable artifacts, referenced from the APIs.json index, with a `url` back to the legal page it was read from.

Notice the pattern. Every structured field carries a `text` field next to it holding the sentence it came from. Countries are ISO 3166-1 alpha-2 codes, so a machine can compare them, but the original wording travels with them, so a human can check them. And `null` is allowed and means something: in the example, nobody could find a statement about KYC, so the file says it doesn't know rather than guessing.

## Why it matters

For a person evaluating an API, eligibility is a filter that should come first and usually comes last. A team in an excluded country, a solo developer looking at a business-only API, or a product in a restricted category can lose days before discovering the door was never open. One short file answers that in a minute.

For agents it matters more. An automated onboarding flow, whether that is a procurement tool or an AI agent asked to find and sign up for a weather API, has to settle eligibility before it does anything else. It can't reliably read a forty-page terms of service and conclude that one clause rules out its user. A structured list of excluded countries, entity types and approval requirements is something it can actually check, and the verbatim text gives it something to quote back to the human who has to make the final call.

It also keeps providers honest with themselves. Writing down who can use your API forces the legal, sales and developer relations versions of the answer to agree.

## Getting it right

- **Quote, don't paraphrase.** The element's value comes from being read verbatim from your own terms. If the structured field and the quoted sentence disagree, the file is worse than nothing.
- **Use `null` for unknown, `false` for no.** `kyb: false` is a statement; `kyc: null` is an admission that the terms don't say. Keep the difference.
- **Date it and link it.** `source_date` and the source `url` let anyone tell when the file was last true. Update it when your terms change, not when someone complains.
- **Keep it narrow.** Eligibility overlaps with [terms of service](https://apicommons.org/common/terms-of-service/), [compliance](https://apicommons.org/common/compliance/), [signup](https://apicommons.org/common/signup/) and [plans](https://apicommons.org/common/plans/). It is not a replacement for any of them; it is the summary of who gets through the door, pointing back to them.

To be honest about where this stands: it is a young element, the schema is at version 0.1.0, and most providers don't publish anything like it themselves yet. Today these files are mostly harvested from providers' pages rather than authored by the providers, which is exactly why the provenance fields are there. The schema and a validator live at [api-commons/eligibility](https://github.com/api-commons/eligibility).

Read the full definition on the [Eligibility element page](https://apicommons.org/common/eligibility/), and if the fields are missing something your onboarding flow needs to know, suggest a change at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
