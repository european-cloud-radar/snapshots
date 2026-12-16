---
title: Scaleway references
identifier: scaleway/references
provider: scaleway
addedAt: 2026-12-10
link: https://www.scaleway.com/en/developers/api/
---

# Scaleway references Datasource

## Table of values

| Name             | Value                                          | Notes                                        |
| ---------------- | ---------------------------------------------- | -------------------------------------------- |
| Identifier       | `scaleway/references`                          |                                              |
| Provider         | [Scaleway](../../providers/scaleway.md) | |
| Path             | `scaleway/references/`                         |                                              |
| Endpoint         | `https://api.scaleway.com/<api>/<version>/...` | In every region or zone its spec declares    |
| Authentication   | Yes                                            | API key of an IAM application without policy |
| Change detection | Full download                                  |                                              |

## Description

The reference lists of Scaleway products that an API key without any permission can
read: what can be deployed, in which version, until when.

- Versions, with their end of life and beta status: Kubernetes (with the CNIs, feature
  gates and admission plugins of each), MySQL and PostgreSQL (with all their settings),
  Redis (with its settings), MongoDB, Kafka, OpenSearch, MessageQ, ClickHouse,
  Serverless SQL, Data Lab (Spark).
- Serverless Functions runtimes, macOS versions of Apple silicon servers, Key Manager
  algorithms, the models Inference deploys.
- Plans and offers: Cockpit, Edge Services, Transactional Email, Web Hosting (offers with
  their options and prices, control panels), domain TLDs with their prices.
- Types: Block Storage volumes (with their price), Public Gateways, Site-to-Site VPN
  gateways; the products Cockpit observes.

Each route is read in every region or zone listed in its spec (the
[`scaleway`](../scaleway.md) datasource): a new region is read as soon as the spec lists
it.

## Layout

```
scaleway/references/<api>/<version>/<route>.json   # {region or zone: response}
```

A global route (Cockpit and Edge Services plans) holds the response alone.

The bigger lists have one file per item instead, under a directory per region, without
their `region` field (it is in the path): an item the same in every region is the same
file, stored once by git.

```
scaleway/references/rdb/v1/database-engines/<region>/<engine>/<version>.json
scaleway/references/inference/v1/models/<region>/<model>.json      # ':' written '@'
scaleway/references/webhosting/v1/offers/<region>/<control panel>/<offer>.json
scaleway/references/domain/v2beta1/tlds/<tld>.json
```

## Excluded

- The types whose answer carries a stock status (database, inference and Data Lab node
  types, Load Balancer types, Instance and Apple silicon server types): they would change
  with the stock.
- The product catalog (every SKU with its price).
- The routes that need a permission (Elastic Metal and Dedibox offers and OS, Kubernetes
  cluster types) or a Project (Instance templates).

More information is available on the [Scaleway developers website](https://www.scaleway.com/en/developers/api/).
