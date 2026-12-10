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
  gates and admission plugins of each), Redis (with its settings), MongoDB, Kafka,
  OpenSearch, MessageQ, ClickHouse, Serverless SQL, Data Lab (Spark).
- Serverless Functions runtimes, macOS versions of Apple silicon servers, Key Manager
  algorithms.
- Plans and offers: Cockpit, Edge Services, Transactional Email, Web Hosting control
  panels.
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

## Excluded

- The types whose answer carries a stock status (database, inference and Data Lab node
  types, Load Balancer types, Instance and Apple silicon server types): they would change
  with the stock.
- The bigger lists: database engines with all their settings, Inference models, Web
  Hosting offers, domain TLDs, the product catalog.
- The routes that need a permission (Elastic Metal and Dedibox offers and OS, Kubernetes
  cluster types) or a Project (Instance templates).

More information is available on the [Scaleway developers website](https://www.scaleway.com/en/developers/api/).
