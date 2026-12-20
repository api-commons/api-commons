---
layout: post
title: "AsyncAPI: Describing the Events, Not Just the Requests"
date: 2026-12-20
tags:
  - API Commons
  - AsyncAPI
  - Events
  - Streaming
image: /assets/images/blog/asyncapi-describing-the-events-not-just-the-requests.png
---

Most of what we describe about APIs assumes a request and a response. You call an endpoint, something comes back, and OpenAPI does a good job of writing that contract down. But a growing share of what APIs actually do does not work that way. Webhooks fire when something changes. Messages land on a Kafka topic. A WebSocket stays open and data flows over it. MQTT brokers pass readings from devices. None of that fits cleanly in a request/response description, and for a long time the answer was a docs page with a list of event names and a few sample payloads.

The AsyncAPI element in API Commons is the pointer to a machine-readable description of that event-driven side of an API. In the element's own words, it is "the AsyncAPI description for an event-driven or streaming API — channels, messages, and bindings for Kafka, MQTT, WebSockets, and other async protocols. The event-driven counterpart to OpenAPI." The specification itself lives at [asyncapi.com](https://www.asyncapi.com/), with the [3.0.0 reference](https://www.asyncapi.com/docs/reference/specification/v3.0.0) as the current major version.

## What it looks like

In an APIs.json, the AsyncAPI element is a property on the API it describes:

```yaml
- type: AsyncAPI
  url: https://developers.example.com/asyncapi
```

The URL points at the AsyncAPI document itself, YAML or JSON, usually published next to the OpenAPI for the same API, in a developer portal or a public GitHub repository. A real example: Slack publishes an AsyncAPI description of its Events API in its [slack-api-specs repository](https://raw.githubusercontent.com/slackapi/slack-api-specs/master/events-api/slack_events_api_async_v1.json). It is worth being honest that it declares AsyncAPI 1.2.0, a version well behind the current one, which says something about how these files get published once and then left alone.

## Why it matters

For consumers, the event side of an API is usually the part that is hardest to integrate with and least documented. You need to know what events exist, what each payload looks like, which channel or topic it arrives on, and what protocol carries it. An AsyncAPI document answers all four in one place, and it can be validated, mocked and used to generate code the same way an OpenAPI can. When an API offers both, having both contracts means you can see the whole surface, not just the half you call.

For agents, it matters even more. An agent reading an APIs.json can find the OpenAPI and work out what it can ask for. Without an AsyncAPI, it has no reliable way to know what the API will tell it without being asked: which changes it can subscribe to, and what will arrive when it does. Pointing to the AsyncAPI from the APIs.json is how you make the event-driven side discoverable by the same route as everything else.

## Getting it right

- **Publish it where the OpenAPI lives, and list both.** If an API has request/response operations and events, the APIs.json entry should carry an OpenAPI property and an AsyncAPI property side by side. Don't make people guess that one exists because they found the other.
- **Describe real messages, with schemas.** A channel list without message payloads is barely better than a docs page. The value is in the message definitions and the schemas behind them, ideally shared with the schemas your OpenAPI already uses.
- **Say what protocol and where.** Bindings and server definitions are what tell someone whether this is Kafka, MQTT, WebSockets or webhooks, and how to connect. Leave them out and the document stops being actionable.
- **Keep it current.** As the Slack example shows, an AsyncAPI published years ago can quietly fall behind both the spec and the API. Version it with the API and treat it as part of the release, not a one-time artifact.

AsyncAPI overlaps with OpenAPI in spirit, and for webhook-only APIs some providers describe callbacks or webhooks inside their OpenAPI instead. That is fine. The AsyncAPI element earns its place where an API is genuinely event-driven or streaming, and that is exactly where the gap in machine-readable description has been widest.

You can find the element at [apicommons.org/common/asyncapi](https://apicommons.org/common/asyncapi/). If you think the definition or the example should change, open an issue or pull request at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
