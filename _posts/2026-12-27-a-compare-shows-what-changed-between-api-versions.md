---
layout: post
title: "A Compare Shows What Actually Changed Between Two Versions of Your API"
date: 2026-12-27
tags:
  - API Commons
  - Compare
  - Diff
  - Versioning
image: /assets/images/blog/a-compare-shows-what-changed-between-api-versions.png
---

Every API changes. Fields get added, parameters get renamed, an endpoint quietly goes away. The people consuming the API find out one of three ways: they read about it ahead of time, they notice it in their own testing, or production breaks. The Compare element in API Commons is about making the first of those the normal one. API Commons defines it as "a comparison artifact or diff between two versions of an API definition, surfacing what changed between releases."

That is a narrow, concrete thing, and I like that about it. It is not a change log written by hand, and it is not a versioning policy. It is the machine-generated difference between version A and version B of the contract, published where people and software can find it.

## What it looks like

In an APIs.json file, a Compare is one more property on the API, pointing to wherever the comparison lives:

```yaml
- type: Compare
  url: https://developers.example.com/compare
```

The URL usually points into the developer portal, next to the reference documentation and the change log, or to a generated report that sits beside the OpenAPI files in the API's repository. Because the element is marked as machine readable, the ideal target is something a tool can parse, not only a page a person reads.

## Why it matters

For consumers, a Compare answers the question that every upgrade starts with: what is different, and will it hurt me? A hand-written change log tells you what the provider thought was worth mentioning. A diff of the definitions tells you what actually changed, including the things nobody remembered to write down. The two work best together, and I would point people to the [Change Log](https://apicommons.org/common/change-log/) element for the human story and to Compare for the receipts.

For providers, producing the comparison is a check on yourself. Most breaking changes are not decisions, they are accidents: a field made required, an enum value dropped, a response type tightened. Running a diff between the published definition and the next one catches those before your consumers do.

For agents, this matters even more. An agent that integrated against last month's definition has no intuition that something moved. If an API publishes a Compare as a discoverable property, an agent or the pipeline that feeds it can check what changed since the version it knows and decide whether its tools still hold. Without it, the only way to know is to fetch both definitions and diff them yourself, assuming you kept the old one.

To be honest about where this element stands: Compare is rarely published as its own property today. Most providers who do this work fold it into release notes, or keep it inside their CI pipeline where nobody outside can see it. It also overlaps with Change Log and with versioning practice generally. I still think it earns its own entry, because "here is the diff" is a different promise than "here is what we wanted to tell you."

## Getting it right

- **Generate it, don't write it.** Use a tool that compares two OpenAPI definitions. Open source options exist, such as [oasdiff](https://github.com/oasdiff/oasdiff), which describes itself as "OpenAPI Diff and Breaking Changes," and [openapi-diff](https://github.com/OpenAPITools/openapi-diff) from OpenAPITools. Run it in the same pipeline that publishes your definition, so the comparison can never fall behind.
- **Call out breaking changes separately.** A list of every changed description is noise. Consumers need the breaking changes first, then additions, then everything else.
- **Name both versions.** A comparison is only useful if it says exactly which two versions it compares, with links to both definitions. "Latest versus previous" is ambiguous a week later.
- **Keep the history.** Publish a comparison for every release, not just the latest one, so someone jumping three versions can see each step.

The element page is at [apicommons.org/common/compare](https://apicommons.org/common/compare/). If you think the definition should be broader, narrower, or merged with something else, open an issue or pull request at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
