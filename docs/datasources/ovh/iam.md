---
title: OVHcloud IAM reference
identifier: ovh/iam
provider: ovh
addedAt: 2026-11-17
link: https://api.eu.ovhcloud.com/console/
---

# OVHcloud IAM reference Datasource

## Table of values

| Name             | Value                                    | Notes                     |
| ---------------- | ---------------------------------------- | ------------------------- |
| Identifier       | `ovh/iam`                                |                           |
| Provider         | [OVHcloud](../../providers/ovh.md) | |
| Path             | `ovh/iam/`                               |                           |
| Endpoint         | `/v2/iam/reference/action`               |                           |
|                  | `/v2/iam/reference/resource/type`        |                           |
| Authentication   | Yes                                      | OAuth2 service account    |
| Change detection | Full download                            |                           |

## Description

Every IAM resource type and action. A new resource type is usually a new product. An API
action that no route of the specs ([`ovh/specs`](specs.md)) declares yet announces an
unpublished route.

## Layout

```
ovh/iam/actions.json          # {resource type: {action: …}}
ovh/iam/resource-types.json
```

More information is available in the [OVHcloud API console](https://api.eu.ovhcloud.com/console/).
