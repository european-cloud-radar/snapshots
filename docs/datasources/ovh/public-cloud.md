---
title: OVHcloud Public Cloud
identifier: ovh/public-cloud
provider: ovh
addedAt: 2026-11-17
link: https://www.ovhcloud.com/en/public-cloud/
---

# OVHcloud Public Cloud Datasource

## Table of values

| Name             | Value                              | Notes                                   |
| ---------------- | ---------------------------------- | --------------------------------------- |
| Identifier       | `ovh/public-cloud`                 |                                         |
| Provider         | [OVHcloud](../../providers/ovh.md) | |
| Path             | `ovh/public-cloud/`                |                                         |
| Endpoint         | `/v1/cloud/project/<id>/...`       | An empty project, used only for reading |
| Authentication   | Yes                                | OAuth2 service account                  |
| Change detection | Full download                      |                                         |

## Description

The references of a Public Cloud project:

- `products.json`: the product models (instances, volumes, load balancers…) and the
  locations where each is sold;
- `flavors.json`: the characteristics and regions of the public instance flavors;
- `reference/`: regions and their services, Managed Kubernetes, Rancher, gateways, load
  balancers, block, file and object storage, private endpoints, Managed Private Registry;
- `capabilities/`: managed databases and analytics (engines, versions, plans, flavors),
  AI Training and Deploy (GPU flavors, presets, images, notebook frameworks), quantum
  processors, Kubernetes admission plugins.

## Layout

```
ovh/public-cloud/products.json            # {product type: {model: [locations]}}
ovh/public-cloud/flavors.json             # {flavor: {region: characteristics}}
ovh/public-cloud/reference/<route>.json
ovh/public-cloud/capabilities/<route>.json
```

## Excluded

- Everything that depends on the project: quotas, activated regions, private flavors,
  links, the project ID.
- The stock of instances and dedicated servers: it changes every hour and would drown
  the history. It is stored outside this repository.

More information is available on the [OVHcloud Public Cloud website](https://www.ovhcloud.com/en/public-cloud/).
