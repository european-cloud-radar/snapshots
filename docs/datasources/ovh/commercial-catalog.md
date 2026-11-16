---
title: OVHcloud commercial catalog
identifier: ovh/commercial-catalog
provider: ovh
addedAt: 2026-12-01
link: https://api.eu.ovhcloud.com/console/
---

# OVHcloud commercial catalog Datasource

## Table of values

| Name             | Value                          | Notes                  |
| ---------------- | ------------------------------ | ---------------------- |
| Identifier       | `ovh/commercial-catalog`       |                        |
| Provider         | [OVHcloud](../../providers/ovh.md) | |
| Path             | `ovh/commercial-catalog/`      |                        |
| Endpoint         | `/v2/commercialCatalog/offers` |                        |
| Authentication   | Yes                            | OAuth2 service account |
| Change detection | Full download                  |                        |

## Description

The offers that can be ordered, with their prices, commitments and validity dates. It is
the successor of the `/v1` order catalogs ([`ovh/catalog`](catalog.md)), filled range by
range: in December 2026 it only holds Public Cloud offers, for some European
subsidiaries.

It gives the **end of sale** and **end of life** dates of each offer (`validity.eosDate`,
`validity.eolDate`), which the `/v1` catalogs do not.

An offer code reads `<universe>-<catalog>-<offer>-<subsidiary>`, e.g.
`public_cloud-cloud-b3-8.consumption-FR`. Offers are saved in one file per range, the
first word of `<offer>`.

## Layout

```
ovh/commercial-catalog/<subsidiary>/<universe>/<catalog>/<range>.json
```

For example `ovh/commercial-catalog/FR/public_cloud/cloud/b3.json`.

More information is available in the [OVHcloud API console](https://api.eu.ovhcloud.com/console/).
