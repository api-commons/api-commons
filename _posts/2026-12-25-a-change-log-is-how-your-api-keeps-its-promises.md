---
layout: post
title: "A Change Log Is How Your API Keeps Its Promises"
date: 2026-12-25
tags:
  - API Commons
  - Change Log
  - Versioning
  - Communication
image: /assets/images/blog/a-change-log-is-how-your-api-keeps-its-promises.png
---

Every API changes. Fields get added, endpoints get deprecated, defaults shift, bugs get fixed in ways somebody was quietly depending on. The question is never whether your API will change, it is whether the people consuming it will find out before or after their integration breaks. A change log is the simplest answer to that problem. It is a dated, accurate record of what changed, kept somewhere consumers can find it without having to email you.

The API Commons definition puts it plainly: communicating change is important for any API provider, and a simple, up-to-date log of what has changed makes change self-service. It doesn't have to be verbose. It does have to be accurate, and it should carry as much useful detail for consumers as you can give them. You will also see it called release notes, what's new, or updates. The name matters less than the habit.

## What it looks like

In an APIs.json file, the change log is a single property pointing at wherever you publish it:

```yaml
- type: ChangeLog
  url: https://developers.example.com/changelog
```

It usually lives in the developer portal next to the docs, as its own page. For an open source API or SDK it is often a `CHANGELOG.md` in the repository. Many of the bigger providers do both, a portal page for the platform and a file per SDK.

There are good public examples to learn from. GitHub publishes a platform-wide [changelog](https://github.blog/changelog/) with an [RSS feed](https://github.blog/changelog/feed/), so you can subscribe instead of checking. Stripe keeps a [changelog](https://docs.stripe.com/changelog) in its docs, tied to its dated API versions. Shopify publishes [recent changes to its platform](https://shopify.dev/changelog) alongside its versioned APIs. None of these are the same shape, which is a useful reminder that there is no single required format.

## Why it matters

For consumers, a change log turns a support conversation into something they can answer on their own. When a response suddenly has a new field, or a call starts returning a different error, the first place a developer should be able to look is a dated entry that explains it. When that entry doesn't exist, the provider pays for it in tickets, and in trust.

It also matters for planning. A deprecation buried in a blog post gets missed. A deprecation listed in the change log, with a date, gives consumers lead time. This is where the change log connects to the rest of the API's operations: the `Deprecation` header ([RFC 9745](https://www.rfc-editor.org/rfc/rfc9745)) and the `Sunset` header ([RFC 8594](https://www.rfc-editor.org/rfc/rfc8594)) can point at documentation through a `Link` relation, and the change log entry is the natural thing for them to point at.

For agents reading an API, the change log is one of the few places that answers "is what I know about this API still true?" An agent that learned an API from an OpenAPI description six months ago has no other way to know what moved since. A change log that is linked from APIs.json, dated consistently, and available as a feed is something a machine can actually check. A change log that is a wall of marketing announcements is not.

## Getting it right

- **Date every entry and tie it to a version.** If your OpenAPI description carries an `info.version`, use the same version in the change log so the two can be lined up. Semantic Versioning gives you a shared meaning for what a major bump implies.
- **Group changes by kind and call out breaking ones.** [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) suggests Added, Changed, Deprecated, Removed, Fixed and Security. You don't have to adopt it wholesale, but a reader should be able to spot a breaking change without reading every line.
- **Offer a feed.** RSS or Atom costs very little and lets consumers, and their tooling, subscribe rather than poll your page.
- **Keep it separate from the blog and the road map.** The blog tells stories, the road map says what is coming, the change log records what happened. They overlap, and it is fine to link between them, but merging them makes the change log harder to trust. Be careful with security fixes, too: coordinate those entries with your advisory process so you don't disclose a problem before consumers can patch.

Honestly, most APIs have something like a change log, but plenty of them are stale, undated, or mixed in with product news. The bar here is low and still often missed. Being accurate and current beats being thorough.

You can read the full element, including the related standards, headers and tooling, at [apicommons.org/common/change-log](https://apicommons.org/common/change-log/). If you think the definition is missing something, suggest a change at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
