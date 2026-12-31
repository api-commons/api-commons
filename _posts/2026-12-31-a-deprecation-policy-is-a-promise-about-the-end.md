---
layout: post
title: "A Deprecation Policy Is a Promise About the End"
date: 2026-12-31
tags:
  - API Commons
  - Deprecation Policy
  - Deprecation
  - Policies
image: /assets/images/blog/a-deprecation-policy-is-a-promise-about-the-end.png
---

Every API will eventually be deprecated. The endpoint you ship today will be renamed, replaced, folded into something else, or switched off. That isn't a failure. It is the normal life of software. The failure is when consumers find out because their integration broke. The [Deprecation Policy](https://apicommons.org/common/deprecation-policy/) element in API Commons is the page, and the machine-readable file, where a provider says ahead of time how that ending will go.

The problem it solves is uncertainty. If I'm building on your API, I want to know how much notice I'll get, how long an old version keeps working after a new one ships, where announcements show up, and what you count as a breaking change. Without a policy, every one of those answers is a guess, and I have to plan around the worst case.

It's a good last post for the year. Endings are worth planning for.

## What it looks like

In an APIs.json file, the deprecation policy is a property of type `DeprecationSchedule`. It points at a small YAML document that holds the policy as structured data:

```yaml
- name: Deprecation Policy
  type: DeprecationSchedule
  description: The deprecation policy of the Example Weather API, harvested from its own page.
  url: deprecation/example-weather-api-deprecation-policy.yml
  source_date: '2026-11-09'
  data:
    deprecation_policy: 0.1.0
    provider: Example Weather API
    url: https://weather.example.com/docs/deprecation
    minimum_notice:
      period: 6 months
      text: We give at least 6 months notice before removing a deprecated endpoint.
    support_window:
      period: 12 months
      text: Each major version is supported for 12 months after its successor ships.
    announcement_channels:
    - channel: changelog
      text: Deprecations are announced in the changelog.
    - channel: email
      text: We also email the owner of every affected API key.
    headers:
      deprecation: true
      sunset: true
      text: Deprecated endpoints return Deprecation and Sunset headers on every response.
    versioning_scheme:
      value: major versions in the path
    breaking_change_definition:
      text: Removing a field, renaming a field, or changing a field type is a breaking change.
```

That example is shortened and the provider is made up. The full shape is in the [API Commons deprecation-policy schema](https://github.com/api-commons/deprecation-policy). The human version usually sits in the developer docs, next to versioning and the changelog. Each field in the YAML keeps the provider's own sentence in `text`, so the structured value never drifts away from what the page actually says.

A real example of the human side is [GitHub's REST API versions page](https://docs.github.com/en/rest/about-the-rest-api/api-versions), which states that "API versions are supported for 24 months after a newer API version is released." That one sentence is a support window, and it's exactly what this element is meant to capture.

## Why it matters

For consumers, a deprecation policy turns an open-ended risk into a date on a calendar. Teams can budget migration work and stop treating every changelog entry as a possible emergency.

For agents, the case is stronger. An agent choosing between two APIs, or deciding whether an integration is safe to keep running, can't read a vague blog post and infer your intentions. It can read `minimum_notice.period: 6 months`. It can also read the HTTP layer at runtime. [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745) defines the `Deprecation` response header and [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594) defines the `Sunset` header. Together with the policy, they let a client notice that it is calling something on its way out, and find out when that call will stop working.

There's a security angle too. Old endpoints that nobody switches off tend to keep old authentication patterns and known issues around. A policy with a real removal date is how that surface eventually goes away.

## Getting it right

- **Put numbers on it.** "We'll give reasonable notice" isn't a policy. A minimum notice period and a support window are the two values consumers care about most.
- **Say where announcements go, then use those places.** A changelog, an email to key owners, a status page. Name them in the policy, and don't announce deprecations anywhere else.
- **Back the words with headers and the spec.** Send `Deprecation` and `Sunset` on deprecated responses, and set `deprecated: true` on the matching operations in your OpenAPI. Linters like [Spectral](https://github.com/stoplightio/spectral) can catch operations that were deprecated without a word of guidance.
- **Define a breaking change.** This is where most policies are thinnest, and it's where most of the arguments start. Write down what you count, so nobody has to guess.

To be honest, this element overlaps with versioning, the change log and the road map, and in practice few providers publish a dedicated deprecation page at all. Usually the policy is a paragraph tucked inside the versioning docs. That's fine, as long as it's written down and can be found. The machine-readable file is what makes it something an agent can act on.

Read the full element at [apicommons.org/common/deprecation-policy](https://apicommons.org/common/deprecation-policy/), and if the schema is missing something your policy needs, suggest a change at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
