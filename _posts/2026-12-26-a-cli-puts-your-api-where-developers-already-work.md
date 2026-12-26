---
layout: post
title: "A CLI puts your API where developers already work"
date: 2026-12-26
tags:
  - API Commons
  - CLI
  - Terminal
  - Tooling
image: /assets/images/blog/a-cli-puts-your-api-where-developers-already-work.png
---

A lot of the work done with an API never happens in a browser or inside an application. It happens in a terminal: someone checking whether a resource exists, a build script creating a test account, a cron job pulling a report, an engineer at 2 a.m. trying to figure out why a webhook didn't fire. The API Commons defines the CLI element simply, as "a command-line interface for working with the API from the terminal and scripts." It is one of the developer experience elements, and it is one of the more practical ones an API provider can publish.

Without a CLI, every one of those terminal tasks means hand-building curl requests, managing tokens in shell variables, and parsing JSON with whatever is lying around. That works, and plenty of people are comfortable doing it, but it pushes the cost of your API's ergonomics onto every consumer, one script at a time. A CLI absorbs that cost once, on the provider's side.

## What it looks like

In an APIs.json file, the CLI is listed as a property of the API, pointing at the page where someone can learn about and install it:

```yaml
- type: CLI
  url: https://developers.example.com/cli
```

The URL usually goes to a documentation page that covers installation, authentication and the core commands, and often links on to the source repository and releases.

There are good public examples to learn from. GitHub publishes the [GitHub CLI](https://cli.github.com/), with its source in the open at [cli/cli](https://github.com/cli/cli). Stripe documents the [Stripe CLI](https://docs.stripe.com/stripe-cli) as a way to "build, test, and manage your Stripe integration from the command line." Twilio has a [Twilio CLI quickstart](https://www.twilio.com/docs/twilio-cli/quickstart) for working with its platform from the terminal. Each of them treats the CLI as a first-class part of the developer experience, documented alongside the API rather than tucked away in a forum post.

## Why it matters

For consumers, a CLI shortens the distance between reading about an API and doing something real with it. Logging in once and running a single command is a much smaller first step than wiring up an SDK in a project. It is also how a lot of operational work gets automated, because a CLI drops straight into shell scripts, CI pipelines and scheduled jobs.

For agents, the CLI matters in a way that has become hard to ignore. Coding agents spend much of their time in a terminal, and a well-designed CLI with predictable commands, useful `--help` output and machine-readable results is something an agent can discover and use without anyone writing a custom integration. Listing the CLI in your APIs.json is how an agent, or a person, finds out it exists in the first place, instead of guessing from a search result.

I'll be honest about the overlap here. A CLI sits close to the SDK element, and many CLIs are thin wrappers around the provider's own SDK. That is fine. They serve different moments: the SDK is for code you ship, the CLI is for work you do. It is also a heavier thing to maintain than a page of documentation, which is why plenty of APIs, including good ones, don't publish one at all.

## Getting it right

- **Authenticate once.** A login command that stores credentials securely, plus support for tokens in environment variables for CI, removes the most common friction in terminal work.
- **Make output machine-readable.** Human-friendly tables are nice, but a `--json` style option is what makes a CLI usable from scripts and by agents.
- **Keep it in step with the API.** A CLI that lags behind the API's current version teaches people the wrong things. Version it, publish release notes, and say which API version it targets.
- **Link it from everywhere it belongs.** Your documentation, your APIs.json, and your getting-started guide should all point to the same CLI page.

You can find the CLI element on its page at [apicommons.org/common/cli](https://apicommons.org/common/cli/). If you think the definition is missing something, or you have a better example to point at, suggest changes at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
