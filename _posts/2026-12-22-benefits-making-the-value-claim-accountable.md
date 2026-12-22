---
layout: post
title: "Benefits: Making the Value Claim Accountable"
date: 2026-12-22
tags:
  - API Commons
  - Benefits
  - Outcomes
  - Value
image: /assets/images/blog/benefits-making-the-value-claim-accountable.png
---

Every API has a benefits page, whether or not anyone calls it that. It is the part of the website that tells you what changes for you if you adopt the thing — not what the API does, but what you get out of it. The [Benefits](https://apicommons.org/common/benefits/) element in API Commons is an attempt to publish those claims in a machine-readable shape, alongside the OpenAPI, the pricing and the terms of service.

I want to be upfront that this is the softest element in the commons. Benefits are marketing. They are the first thing a buyer reads and the last thing anyone holds a provider to. The point of the element is not to make marketing rigorous. It is to make it accountable. A benefit that names who it is for, the measure that would have to move for it to be true, and a link to evidence that it did, is a different object from one that does none of those. Publishing both in the same shape makes the difference visible without anyone having to argue about it.

Benefits sit one level above features. A feature is a capability — webhooks, idempotency keys, a sandbox. A benefit is the result someone expects from using it — fewer failed payments, a faster onboarding, less code to maintain.

## What it looks like

In an APIs.json file, Benefits is a property that can point at a benefits page and also carry the claims inline:

```yaml
- name: Benefits
  type: Benefits
  url: https://example.com/benefits
  source_date: '2026-08-17'
  data:
    - name: Reduce onboarding time
      description: Get a new customer live without a services engagement.
      audience: business
      category: speed
      metric: days from contract signature to first successful call
      evidence_url: https://example.com/case-studies/onboarding
```

The `url` usually points at a product or "why us" page on the provider's main website, and the [Benefits schema](https://github.com/api-commons/benefits) behind the element is a JSON Schema with a validator and a couple of examples.

You can see the raw material on any provider's site today. Stripe's payments page describes itself as a way to "capture more revenue with a unified payments solution that eliminates the need for one-off merchant account, payment gateway, and processor integrations." Twilio's messaging page promises to help you "build deeper customer relationships." Both are benefits. Neither, as written, names a measure or links evidence in a way a machine could pick up — which is the gap this element is meant to fill, not a criticism of either company.

## Why it matters

For people consuming an API, benefits are how you decide whether to bother reading the docs at all. Having them as structured data means you can compare claims across providers in the same category, and notice which ones come with evidence and which ones are slogans.

For agents, this matters more than it first appears. An agent asked to pick a payments or messaging provider for someone is going to read the benefits whether they are structured or not, and it will take them at face value. Giving each claim an `audience`, a `metric` and an `evidence_url` gives the agent something to weigh instead of something to repeat. The absence of evidence is information too, and the schema says so plainly: do not invent an evidence link to fill the field.

## Getting it right

- **Name the audience.** The same API often benefits a developer and a buyer for opposite reasons. A claim addressed to everyone usually lands with no one.
- **State the measure, not the number.** "Days from signup to first successful call" is a metric you can be held to. "10x faster" without a measure is not.
- **Link evidence only when it exists.** A case study, benchmark or report substantiates a claim. Leave the field empty rather than pointing at a generic marketing page.
- **Be careful with security and compliance claims.** "Offload integration security" and "SOC 2 compliant" are routinely read as stronger than they are. Offloading moves credentials to another trust boundary, and a provider's certification does not transfer to its consumers. Say which obligations actually move.

Benefits overlap with features, use cases and solutions, and it is fair to ask whether we need all four. My answer is that they answer different questions, and keeping benefits separate is what lets you trace each claim back to the feature that delivers it.

You can read the full definition on the [Benefits element page](https://apicommons.org/common/benefits/), and if you think it is wrong or missing something, open an issue or pull request at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
