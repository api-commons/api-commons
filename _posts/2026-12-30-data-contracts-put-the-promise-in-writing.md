---
layout: post
title: "Data Contracts Put the Promise Behind Your Data in Writing"
date: 2026-12-30
tags:
  - API Commons
  - Data Contract
  - Data
  - Governance
image: /assets/images/blog/data-contracts-put-the-promise-in-writing.png
---

An API contract tells you how to ask for something. It rarely tells you what you can count on once the data arrives. Which fields are always populated? What does `status` actually mean? How fresh is the data, and who do you call when it breaks? Those answers usually live in someone's head, a wiki page, or a Slack thread. A data contract is the place to write them down.

API Commons defines the [Data Contract](https://apicommons.org/common/data-contract/) element as a data contract describing the schema, semantics, quality guarantees, and SLAs for a data product exchanged between producer and consumer. The important word there is *between*. A data contract is an agreement, not just a schema. The producer commits to a shape and a level of quality, and the consumer gets something they can build on and test against.

## What it looks like

In an APIs.json file, a data contract is one more property pointing at a machine-readable document:

```yaml
- type: DataContract
  url: https://developers.example.com/data-contract
```

The document itself usually lives in the same repository as the data product or API, next to the OpenAPI or JSON Schema it relates to, so it gets versioned and reviewed with the code that produces the data.

There is a real standard to use for that document. The [Open Data Contract Standard (ODCS)](https://bitol-io.github.io/open-data-contract-standard/latest/), developed under the Bitol project in the [LF AI & Data Foundation](https://github.com/bitol-io/open-data-contract-standard), is a YAML format that covers schema, data quality rules, service levels, ownership and support. Tooling exists around it too. The open source [Data Contract CLI](https://github.com/datacontract/datacontract-cli) tests whether data in a warehouse or stream actually matches its contract.

## Why it matters

For consumers, a data contract turns assumptions into something checkable. Instead of discovering that a column went null last Tuesday, you have a stated quality guarantee and an owner to hold to it. Schema tells you the type of a field. A contract tells you whether it can be empty, what range is valid, how often it is refreshed, and what happens when that changes.

For agents, the case is stronger. An agent reading an API can parse a schema, but it can't infer intent or reliability from one. A published contract gives it semantics and limits in a form it can reason over: this dataset is updated daily, this field is personal data, this is the support contact. That is the difference between an agent guessing and an agent acting on stated facts.

There is also a governance angle, which is why the element carries the Governance tag. Contracts give platform teams a single artifact to review for ownership, classification and service levels across data products, the same way OpenAPI gave them one for APIs.

## Where it is thin

I want to be honest about adoption. Data contracts grew up in the data engineering world, around warehouses, lakehouses and streams, not around public REST APIs. You will find them inside organizations far more often than published on a developer portal. Some API platforms expose contracts as a resource. [Collate's Data Contracts API](https://apis.io/apis/collate/collate-data-contracts-api/), indexed on APIs.io, manages them for data assets. But a public API publishing its own data contract next to its OpenAPI is still rare.

There is also overlap to be aware of. Schema belongs in OpenAPI or JSON Schema, and service levels can live in a separate SLA element. A data contract shouldn't duplicate those. It should reference them and add what they lack: semantics, quality rules, and who is accountable.

## Getting it right

- **Use a standard format.** ODCS is open and has tooling. A contract in a bespoke format is just another wiki page.
- **Make it testable.** Every quality guarantee should be something a tool can check. If it can't be checked, it is a hope, not a contract.
- **Name an owner.** A contract without a responsible team and a support channel has no one to enforce it.
- **Version it with the data.** Keep it in the repo and change it through review, so consumers can see what changed and when.

If you publish APIs that hand out data people depend on, a data contract is a good way to say what you are promising. Read the [Data Contract element](https://apicommons.org/common/data-contract/), and if you think the definition should change, suggest it at [github.com/api-commons/api-commons](https://github.com/api-commons/api-commons).
