---
title: Infomaniak API spec
identifier: infomaniak
provider: infomaniak
addedAt: 2026-11-24
link: https://developer.infomaniak.com/
---

# Infomaniak API spec Datasource

## Table of values

| Name             | Value                                 | Notes |
| ---------------- | ------------------------------------- | ----- |
| Identifier       | `infomaniak`                          |       |
| Provider         | [Infomaniak](../providers/infomaniak.md) | |
| Path             | `infomaniak/`                         |       |
| Endpoint         | `https://developer.infomaniak.com/`   |       |
| Authentication   | No                                    |       |
| Change detection | Full download                         |       |

## Description

The OpenAPI spec of the Infomaniak API, covering every product: Public Cloud, kDrive,
mail, streaming…

Infomaniak publishes one 10 MB spec that merges the specs of its products, and prefixes
each schema name with the hash of the spec it comes from (`91ac10ff_File` is a kDrive
schema). The spec is split back into one file per product: the schemas by that hash,
each route with the schemas it uses most. What belongs to no product goes to
`common.json`.

## Layout

```
infomaniak/specs/infomaniak/<product>.json   # core, drive, dns, public-cloud, kchat…
infomaniak/specs/infomaniak/common.json
```

## Excluded

- The OpenStack APIs of its Public Cloud: they are not in the spec.

More information is available on the [Infomaniak developer portal](https://developer.infomaniak.com/).
