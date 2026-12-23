---
layout: post
title: "A Blog Feed Is How Your API Tells People What Changed"
date: 2026-12-23
tags:
  - API Commons
  - Blog Feed
  - RSS
  - News
image: /assets/images/blog/a-blog-feed-is-how-your-api-tells-people-what-changed.png
---

Most API providers have a blog. Some of it is marketing, but a good share of it is the news an integrator actually needs: a new endpoint, a deprecation window, a pricing change, a security notice, a new SDK. The problem is that a blog is a web page, and nobody is going to sit and refresh a web page. The [Blog Feed](https://apicommons.org/common/blog-feed/) element in API Commons is the small, old, unglamorous fix for that: a machine-readable RSS or Atom feed of the blog, so updates can be tracked programmatically.

There is nothing new here, and that is the point. RSS 2.0 and Atom ([RFC 4287](https://www.rfc-editor.org/rfc/rfc4287)) have been around for roughly two decades, every feed reader and most automation tools understand them, and most blogging platforms generate one without anyone asking. The gap is rarely that a feed doesn't exist. It is that nobody can find it, and nothing in the API's own metadata points at it.

## What it looks like

In an APIs.json file, the blog feed is one more property alongside the OpenAPI, the documentation and the rest:

```yaml
- type: BlogFeed
  url: https://developers.example.com/blog-feed
```

The URL usually lives next to the blog itself, as `/feed`, `/feed.xml`, `/rss` or `/atom.xml`. A few real ones I checked today: GitHub publishes its changelog as RSS at [github.blog/changelog/feed/](https://github.blog/changelog/feed/), Twilio's blog has an RSS feed at [twilio.com/en-us/blog/feed](https://www.twilio.com/en-us/blog/feed), and this blog publishes an Atom feed at [apicommons.org/feed.xml](https://apicommons.org/feed.xml).

## Why it matters

For consumers, a feed turns "I hope I notice" into "I will be told." Drop it into a reader, a Slack channel or a team's monitoring, and a breaking-change announcement arrives where people already are, instead of being discovered after something breaks.

For agents, it matters more. An agent reading an API can see the spec, but the spec only describes the present. The feed is where the provider talks about time: what is new, what is going away, what happened last Tuesday. If an APIs.json points at the feed, an agent can check it before it integrates, or keep watching it after, without scraping HTML and guessing which posts are announcements.

I'll be honest about where this element is thin. It overlaps with a changelog, a status page and release notes, and many providers fold all of that into one blog. A blog feed mixes product news with event recaps and thought leadership, so it is a noisy signal. It is still better than no signal, and it is usually free to publish because the platform already makes it.

## Getting it right

- **Point at the feed, not the blog page.** The URL in the `BlogFeed` property should return RSS or Atom XML with the right content type, not the HTML blog index.
- **Advertise it in the page too.** A `<link rel="alternate" type="application/rss+xml">` tag in the blog's HTML head lets readers and crawlers find it on their own.
- **Keep it complete enough to be useful.** Titles, dates, links and a summary at minimum. A feed of ten bare titles tells a machine very little.
- **Separate the signal if you can.** If changes and deprecations matter to integrators, give them their own changelog feed or a tagged category feed, and list that alongside the blog feed.

The [Blog Feed element page](https://apicommons.org/common/blog-feed/) has the definition. If you think it should say more, or be merged with the changelog, suggest it at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
