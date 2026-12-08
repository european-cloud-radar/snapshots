---
title: OVHcloud API specs
identifier: ovh/specs
provider: ovh
addedAt: 2026-11-16
link: https://api.eu.ovhcloud.com/console/
---

# OVHcloud API specs Datasource

## Table of values

| Name             | Value                                         | Notes                                    |
| ---------------- | --------------------------------------------- | ---------------------------------------- |
| Identifier       | `ovh/specs`                                   |                                          |
| Provider         | [OVHcloud](../../providers/ovh.md) | |
| Path             | `ovh/specs/`                                  |                                          |
| Endpoint         | `https://api.<region>.ovhcloud.com/{v1,v2}/`  | Regions `eu`, `ca`, `us`                 |
| Authentication   | No                                            |                                          |
| Change detection | Full download                                 |                                          |

## Description

The OpenAPI 3 spec of every API of `/v1` and `/v2`, in every region.

`/v2` is saved once per schema version advertised by the console (`2025-01`, `2026-06`…),
selected with the `X-Schemas-Version` header. Diff two version directories to see what a
new version changes.

The AI Solutions API (AI Training, Notebooks, Deploy) is served apart by each AI region
(`gra`, `bhs`) and saved under `ai-solutions/`.

The KMS REST API is served apart by each KMS region too, at
`https://<KMS region>.okms.ovh.net/swagger/swagger.yaml` (JSON despite its name).
The regions serve the same spec but for its server URL: only `eu-west-par` is saved,
under `kms/`.

Watch the schemas that no route uses yet: OVHcloud publishes the models of a feature
before its routes.

## Layout

```
ovh/specs/<region>/v1/<api>.json
ovh/specs/<region>/v2/<schema version>/<api>.json
ovh/specs/ai-solutions/<AI region>.json
ovh/specs/kms/eu-west-par.json
```

## Excluded

- `x-code-samples` and `x-expanded-response`: bulky and auto-generated.

More information is available in the [OVHcloud API console](https://api.eu.ovhcloud.com/console/).
