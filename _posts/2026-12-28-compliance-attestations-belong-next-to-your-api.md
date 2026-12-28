---
layout: post
title: "Compliance attestations belong next to your API, not buried in a sales call"
date: 2026-12-28
tags:
  - API Commons
  - Compliance
  - Certifications
  - Trust
image: /assets/images/blog/compliance-attestations-belong-next-to-your-api.png
---

Before anyone at a bank, a hospital or a large enterprise can put your API into production, somebody has to answer a question that has nothing to do with endpoints: is this provider audited, and against what? SOC 2, ISO 27001, HIPAA, GDPR. The answer usually exists. It just tends to live in a PDF behind a form, a trust center page written for procurement, or an email thread with a sales engineer. The [Compliance](https://apicommons.org/common/compliance/) element in API Commons is about taking those attestations and certifications and publishing them as a machine-readable property of the API itself.

The problem it solves is simple. The people integrating an API and the people approving it are rarely the same people, and they waste weeks passing the same questions back and forth. A structured statement of which frameworks apply, what type of audit it was, what it covered, and how to get the report shortens that loop for everyone.

## What it looks like

In an APIs.json file, compliance shows up as a property of type `Attestations`, pointing at a small YAML document:

```yaml
- name: Compliance
  type: Attestations
  description: The compliance of the Example Weather API, harvested from its own page.
  url: compliance/example-weather-api-compliance.yml
  source_date: '2026-11-09'
  data:
    compliance: 0.1.0
    provider: Example Weather API
    aid: example-weather-api
    url: https://trust.weather.example.com/
    trust_center:
      url: https://trust.weather.example.com/
    attestations:
    - framework: SOC2
      type: Type II
      scope: Forecast API and developer portal
      period: 12 months
      issuer: An independent third-party auditor
      report_access: nda
      text: Example Weather API has completed a SOC 2 Type II audit. The report is available under
        NDA.
    - framework: ISO27001
      type: certified
      scope: null
      period: null
      issuer: null
      report_access: on_request
      text: We are ISO/IEC 27001 certified. Certificates are available on request.
```

I trimmed the derivation block from the full example on the element page. The source of truth usually lives on a provider's trust center or security page. The compliance document is a structured, dated reading of that page, sitting alongside the OpenAPI and the rest of the API's operations in the repo or portal.

## Why it matters

For consumers, it turns a procurement scavenger hunt into a lookup. You can see at a glance that a SOC 2 report is Type II, that it covers the API and not just the corporate office, and that you will need to sign an NDA to read it. Notice the `null` values in the ISO entry: the honest answer is often "we claim it, but we didn't say the scope." Publishing the gap is more useful than papering over it.

For agents, it matters more than people think. An agent choosing between two providers on behalf of a regulated business can't read a sales deck, and shouldn't guess. A `framework`, a `type` and a `report_access` field are things it can filter on, and the `text` field preserves the provider's own words so the claim can be traced back to its source.

I'll be honest about where this element is thin. It records claims; it does not verify them. A compliance document saying "SOC 2 Type II" is only as good as the audit behind it, and few providers publish this in any structured form yet. It also overlaps with security and terms-of-service properties, and the line between them is not always clean.

## Getting it right

- **Quote, don't summarize.** Keep the `text` field as the provider's own sentence, and keep `source_date`, so anyone can check the claim against the page it came from.
- **Be specific about scope.** "SOC 2" for the whole company is not the same as SOC 2 for the API. If the scope isn't stated, leave it `null` rather than assuming.
- **Say how to get the report.** `report_access` (public, NDA, on request) is often the single most useful field for the person doing the review.
- **Lean on existing work.** For control-level detail, NIST's [OSCAL](https://pages.nist.gov/OSCAL/) is a machine-readable language for security controls and assessments, and the Cloud Security Alliance's [STAR Registry](https://cloudsecurityalliance.org/star/registry) is a public registry where cloud providers publish their assessments. The API Commons [compliance schema and validator](https://github.com/api-commons/compliance) keep the APIs.json side simple.

You can find the full element definition at [apicommons.org/common/compliance](https://apicommons.org/common/compliance/). If you think the schema is missing a field, or gets something wrong, open an issue or pull request at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
