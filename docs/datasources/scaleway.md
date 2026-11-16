---
title: Scaleway API specs
identifier: scaleway
provider: scaleway
addedAt: 2026-11-19
link: https://www.scaleway.com/en/developers/api/
---

# Scaleway API specs Datasource

## Table of values

| Name             | Value                                          | Notes                                  |
| ---------------- | ---------------------------------------------- | -------------------------------------- |
| Identifier       | `scaleway`                                     |                                        |
| Provider         | [Scaleway](../providers/scaleway.md) | |
| Path             | `scaleway/`                                    |                                        |
| Endpoint         | `https://www.scaleway.com/en/developers/api/`  |                                        |
| Authentication   | No                                             |                                        |
| Change detection | Content hash                                   | Hash in the file name of each script   |

## Description

The OpenAPI spec of every version of every Scaleway API.

The developers website renders each spec from a script whose file name carries a hash of
its content. `index.json` records that script for each spec, and a spec is downloaded
again only when its hash changes.

## Layout

```
scaleway/specs/<api>/<version>.json
scaleway/index.json                    # script (content hash) of each spec
```

## Excluded

- `x-codeSamples`: bulky and auto-generated.

More information is available on the [Scaleway developers website](https://www.scaleway.com/en/developers/api/).
