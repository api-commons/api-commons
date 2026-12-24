---
layout: post
title: "Bruno Collections Put Your API Requests Where Your Code Already Lives"
date: 2026-12-24
tags:
  - API Commons
  - Bruno Collection
  - Bruno
  - Collection
  - Testing
image: /assets/images/blog/bruno-collections-put-your-api-requests-in-git.png
---

Most API providers eventually ship some kind of collection, a ready-made set of requests a developer can load into a client and start making calls without writing anything. For a long time that meant one particular cloud-synced tool. The Bruno Collection element in API Commons covers a different take on the same idea: a Git-friendly, file-based set of API requests for the open-source [Bruno](https://www.usebruno.com/) client.

The problem it solves is simple to state. A collection that lives in someone's cloud workspace drifts away from the API it describes. Nobody reviews it, nobody versions it alongside the code, and the copy a consumer downloads may be months behind. Bruno takes the opposite approach. According to its [README](https://github.com/usebruno/bruno), Bruno stores collections directly in a folder on your filesystem, you collaborate on them with Git or any version control you like, and the client is offline-only, with no plans to add cloud sync. It is MIT licensed. Bruno started with its own plain-text format, the [Bru markup language](https://docs.usebruno.com/bru-lang/overview), and the README now says it saves requests using [OpenCollection](https://www.opencollection.com/) YAML, which describes itself as an open specification for API collections, built by Bruno and supported by the community.

So a Bruno collection is a directory of text files. That is the whole point, and it is why it belongs in an API's operations.

## What it looks like

In an APIs.json file, a Bruno collection is a single property pointing at where the collection can be found:

```yaml
- type: BrunoCollection
  url: https://developers.example.com/bruno-collection
```

In practice the URL usually points at a folder in a public Git repository, often the same repository that holds the OpenAPI definition, or at a download from the developer portal's getting-started page.

## Why it matters

For consumers, a collection is the shortest path from reading about an API to making a successful call. A Bruno collection adds something a cloud workspace doesn't: you can clone it, diff it, open a pull request against it, and keep your own copy in your own repository next to the code that calls the API. Environments and auth sit beside the requests as files you can read.

For providers, keeping the collection in Git means it can go through the same review and release process as everything else. When an endpoint changes, the request that exercises it can change in the same pull request.

For agents reading an API, the property is a pointer to concrete, runnable examples, real requests with real paths, headers and bodies, rather than prose. An agent that finds a `BrunoCollection` entry in APIs.json knows where to find working calls without scraping a portal.

I should be honest about where this element stands. When I searched the apis.io catalog today I found Bruno itself listed, but I did not find providers publishing a `BrunoCollection` property in their APIs.json. That is the gap this element is meant to name. Lots of teams keep Bruno collections in their repositories already. Very few tell anyone where they are. The element also overlaps with the other collection formats in API Commons. A provider doesn't need all of them, but it should say which ones it publishes.

## Getting it right

- **Keep it next to the definition.** Put the collection in the same repository as your OpenAPI, so a change to one shows up as a change to the other.
- **Never commit secrets.** Ship environment files with placeholders, and keep real keys in local, ignored files. A Git-friendly collection is also a Git-leakable one.
- **Make it runnable from zero.** Order the requests the way a new developer would make them: authenticate, list, create, read. Collections that assume existing state frustrate the people they're meant to help.
- **Point to it from APIs.json.** A collection nobody can find doesn't help anyone. Add the `BrunoCollection` property with a stable URL, and update it when the collection moves.

You can find the element at [apicommons.org/common/bruno-collection](https://apicommons.org/common/bruno-collection/). If you think the definition is missing something, or you publish a Bruno collection and want to share how you do it, suggest changes at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
