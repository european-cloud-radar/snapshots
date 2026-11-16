---
title: OVHcloud
identifier: ovh
company: OVH SAS
link: https://www.ovhcloud.com/
---

# OVHcloud

[OVHcloud](https://www.ovhcloud.com/) is a French cloud provider: bare metal servers,
VPS, Public Cloud (OpenStack), managed Kubernetes and databases, AI and storage.

## Datasources

| Identifier                                                          | Description                                    | Added      |
| ------------------------------------------------------------------- | ---------------------------------------------- | ---------- |
| [`ovh/specs`](../datasources/ovh/specs.md)                          | OpenAPI specs of `/v1` and `/v2`, per region   | 2026-11-16 |
| [`ovh/labs`](../datasources/ovh/labs.md)                            | Labs projects and their status                 | 2026-11-16 |
| [`ovh/ai-endpoints`](../datasources/ovh/ai-endpoints.md)            | AI Endpoints models, prices and end of life    | 2026-11-17 |
| [`ovh/iam`](../datasources/ovh/iam.md)                              | IAM resource types and actions                 | 2026-11-17 |
| [`ovh/references`](../datasources/ovh/references.md)                | Reference routes: locations, regions, features | 2026-11-17 |
| [`ovh/public-cloud`](../datasources/ovh/public-cloud.md)            | Public Cloud products, flavors, capabilities   | 2026-11-17 |
| [`ovh/catalog`](../datasources/ovh/catalog.md)                      | `/v1` order catalogs and prices                | 2026-12-01 |
| [`ovh/commercial-catalog`](../datasources/ovh/commercial-catalog.md) | `/v2` commercial catalog, end of sale and life | 2026-12-01 |

## Data

The data belongs to OVHcloud. It is downloaded from `api.<region>.ovhcloud.com`,
`labs.ovhcloud.com` and `catalog.endpoints.ai.ovh.net`, some of it with an authenticated
OVHcloud account. "OVHcloud" and "OVH" are trademarks of OVH SAS.

More information is available in the [OVHcloud API console](https://api.eu.ovhcloud.com/console/).
