---
title: OVHcloud order catalogs
identifier: ovh/catalog
provider: ovh
addedAt: 2026-12-01
link: https://api.eu.ovhcloud.com/console/
---

# OVHcloud order catalogs Datasource

## Table of values

| Name             | Value                                                          | Notes |
| ---------------- | -------------------------------------------------------------- | ----- |
| Identifier       | `ovh/catalog`                                                  |       |
| Provider         | [OVHcloud](../../providers/ovh.md) | |
| Path             | `ovh/catalog/`                                                 |       |
| Endpoint         | `/v1/order/catalog/public/<catalog>?ovhSubsidiary=<subsidiary>` |       |
| Authentication   | No                                                             |       |
| Change detection | Full download                                                  |       |

## Description

The plans and addons that can be ordered, per product range (bare metal servers, VPS,
Public Cloud…): their product, configurations, technical details and prices. A plan code
that shows up here can be ordered.

Each catalog is split into one file per product, so that a run only rewrites the
products that changed.

## Layout

```
ovh/catalog/<region>/<subsidiary>/<catalog>/<product>.json
```

## Excluded

- Subsidiaries that share a currency: their catalogs only differ by the tax rate, so one
  subsidiary is kept per currency.
- The fields derived from the price: formatted price, tax, wording.

See also [`ovh/commercial-catalog`](commercial-catalog.md), its `/v2` successor.
