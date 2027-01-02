---
layout: post
title: "Write Down How Your API Changes Before It Changes"
date: 2027-01-02
tags:
  - API Commons
  - Evolution
  - Versioning
  - Compatibility
image: /assets/images/blog/write-down-how-your-api-changes.png
---

Every API changes. Fields get added, endpoints get retired, a status code that meant one thing starts meaning something slightly different. The question for anyone building on an API isn't whether it will change. It's whether they will see the change coming, and whether it will break them when it arrives. The [Evolution](https://apicommons.org/common/evolution/) element in API Commons is the place where a provider answers that question in writing: "a description of how an API or schema evolves over time — versioning rules, compatibility guarantees, and the change policy consumers can rely on."

Most providers have a policy like this somewhere. It lives in the heads of the platform team, a paragraph in a FAQ, or a changelog that shows what happened without saying what will happen. The Evolution element asks for the forward-looking version: the rules you commit to before the next change ships.

## What it looks like

In an APIs.json file, Evolution is one more property on an API, pointing at the page where the policy lives:

```yaml
- type: Evolution
  url: https://developers.example.com/evolution
```

That page usually sits in the developer portal, next to the changelog and the versioning docs. Sometimes it is the versioning page.

Two public examples show the range. Stripe's [versioning documentation](https://docs.stripe.com/api/versioning) explains that requests can be pinned with a `Stripe-Version` header, that monthly releases carry no breaking changes, and that breaking changes are grouped into a major release twice a year. GitHub's [API versions page](https://docs.github.com/en/rest/about-the-rest-api/api-versions) uses an `X-GitHub-Api-Version` header, says versions are supported for 24 months after a newer one is released, and commits to advance notice before breaking changes. They are different policies, but both are written down, specific, and something a consumer can plan around.

## Why it matters

For people building on an API, an evolution policy turns change into a schedule. If I know a version is supported for two years after it's replaced, I can budget the upgrade. If I know additive changes can happen at any time, I know to write clients that ignore fields they don't recognize. Without a policy, every deploy on the provider's side is a possible outage on mine, and the only way to find out is in production.

For agents the case is stronger. An agent reading an API through its OpenAPI and APIs.json has no memory of last quarter's migration email and no hallway conversation to lean on. What a machine can find is the policy linked from the index. An Evolution entry tells it which header pins behavior, what counts as a breaking change, and how long it can rely on what it sees today. That is the difference between an integration an agent can keep running and one it has to rediscover every time something shifts.

To be honest about where this element stands: it overlaps with neighbors. Versioning, change logs, deprecation policies and sunset signals (the `Sunset` HTTP header, [RFC 8594](https://datatracker.ietf.org/doc/html/rfc8594)) all cover parts of the same ground, and many providers will point several of those properties at the same page. That's fine. Evolution is the umbrella: the statement of intent that the changelog, the deprecation notices and the version headers carry out.

## Getting it right

- **Define "breaking."** Say which changes you treat as safe (new optional fields, new endpoints, new enum values) and which ones need a new version. Stripe says outright that it can add new values as a backward-compatible change. Consumers need that kind of line drawn for them.
- **Put numbers on support windows.** "We'll give notice" is weaker than "supported for 24 months after a replacement ships." A number is something people can plan around.
- **Name the mechanism.** Say whether a version is pinned by header, path, account setting or something else, and what happens when the client doesn't pin one.
- **Link it, and keep it linked.** Point the APIs.json entry at a stable URL, and connect the policy to the changelog and deprecation pages so readers can check the promise against what you actually did.

An evolution policy is a small document that gets read rarely and matters a lot when it does. Writing it down is how you stop your API's changes from being a surprise.

Read the element definition at [apicommons.org/common/evolution](https://apicommons.org/common/evolution/), and if you think it should say more or less, suggest changes at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
