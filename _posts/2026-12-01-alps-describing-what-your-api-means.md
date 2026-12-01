---
layout: post
title: "ALPS: Describing What Your API Means, Not Just How It Is Shaped"
date: 2026-12-01
tags:
  - API Commons
  - ALPS
  - Semantics
  - Hypermedia
image: /assets/images/blog/alps-describing-what-your-api-means.png
---

Most of the machine-readable contracts we publish for APIs describe shape. An OpenAPI document tells you the paths, the parameters, the request and response bodies, and the status codes. That is a lot, and it is useful, but it is tied to one style of API over HTTP, and it says surprisingly little about what any of it *means*. A field called `status` on an order and a field called `status` on a ticket look the same to a schema. An operation that archives a record and one that deletes it can look nearly identical too.

ALPS, Application-Level Profile Semantics, is an attempt to describe that missing layer. The API Commons definition puts it this way: an ALPS document describes the semantics of an API's data and affordances independent of any single media type or protocol. The data is the vocabulary, the things and properties your API talks about. The affordances are the actions available, and whether they are safe, unsafe, or idempotent. The same profile can sit behind a JSON API, an HTML interface, a hypermedia format, or something else entirely, because it is not describing the wire format at all.

ALPS has been around for a while. It lives at [alps.io](http://alps.io/), the spec documents are maintained in the open on [GitHub](https://github.com/alps-io/spec), and it has been published as an [IETF Internet-Draft](https://datatracker.ietf.org/doc/draft-amundsen-richardson-foster-alps/). It comes out of the hypermedia community, and it is worth being honest that it has stayed a niche artifact. When I went looking in the APIs.io catalog today for providers who list an ALPS document in their APIs.json, I did not find one I could point to. That is part of why it is worth writing about.

## What it looks like

In an APIs.json file, an ALPS profile is just another property on the API, pointing at wherever the document lives:

```yaml
- type: ALPS
  url: https://developers.example.com/alps
```

The profile itself is usually a JSON, YAML or XML document published alongside the rest of an API's contracts, next to the OpenAPI on the developer portal or in the API's repository. Some APIs also link to their profile from responses, so a client can discover the semantics from the API itself.

## Why it matters

For consumers, ALPS answers the question that comes right after "how do I call this?" which is "what am I actually doing?" A profile gives each concept a name and a description in one place, so the meaning of a `customer` or a `cancel` action is written down once instead of being inferred from field names across dozens of endpoints. It also makes it easier to see when two APIs are talking about the same thing, which matters when you are integrating more than one.

For agents, this is where things get interesting. An agent reading an API is trying to map a goal onto available actions. Shape alone does not tell it whether an action is safe to try, whether repeating it is harmless, or what a property refers to in the real world. ALPS describes exactly that: vocabulary plus affordances, with their safety marked. That is the kind of context agents are currently guessing at from operation summaries and descriptions.

It also helps the people designing APIs. Writing the profile first, before choosing paths or formats, forces a conversation about the domain rather than the URL structure, and the result can be reused across more than one interface.

## Getting it right

- **Treat it as a companion, not a replacement.** ALPS does not replace OpenAPI or AsyncAPI. It describes meaning; they describe the interface. Publish both and list them in the same APIs.json.
- **Mark affordances honestly.** The value of saying an action is safe, unsafe, or idempotent disappears the moment one of those labels is wrong. Check them against how the API actually behaves.
- **Write real descriptions.** A profile full of names with no documentation is just another list of fields. The text is where the semantics live.
- **Expect to explain it.** Because so few APIs publish ALPS, many consumers will not know what it is. A sentence on your developer portal about why it is there goes a long way.

There is overlap here with other elements in the commons, JSON-LD and vocabularies in particular, and it is fair to ask whether a provider needs all of them. My take is that ALPS is the one that cares most about actions, not just data, and that is the part agents most need help with.

You can find the ALPS element at [apicommons.org/common/alps/](https://apicommons.org/common/alps/). If you think the definition or example should change, or you publish an ALPS profile and want to be pointed at, open an issue or pull request at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
