---
title: Hetzner API specs
identifier: hetzner
provider: hetzner
addedAt: 2026-11-24
link: https://docs.hetzner.cloud/
---

# Hetzner API specs Datasource

## Table of values

| Name             | Value                          | Notes                             |
| ---------------- | ------------------------------ | --------------------------------- |
| Identifier       | `hetzner`                      |                                   |
| Provider         | [Hetzner](../providers/hetzner.md) | |
| Path             | `hetzner/`                     |                                   |
| Endpoint         | `https://docs.hetzner.cloud/`  |                                   |
| Authentication   | No                             |                                   |
| Change detection | ETag                           | Sent back with the next request   |

## Description

The OpenAPI specs of the Hetzner Cloud API (`cloud`) and the Hetzner API (`hetzner`).

`etags.json` records the ETag of the last answer for each spec. It is sent with the next
request, so an unchanged spec is not downloaded again.

## Layout

```
hetzner/specs/<api>.json     # cloud, hetzner
hetzner/etags.json
```

More information is available in the [Hetzner developer documentation](https://docs.hetzner.cloud/).
