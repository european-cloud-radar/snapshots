---
title: OVHcloud references
identifier: ovh/references
provider: ovh
addedAt: 2026-11-17
link: https://api.eu.ovhcloud.com/console/
---

# OVHcloud references Datasource

## Table of values

| Name             | Value                                          | Notes                  |
| ---------------- | ---------------------------------------------- | ---------------------- |
| Identifier       | `ovh/references`                               |                        |
| Provider         | [OVHcloud](../../providers/ovh.md) | |
| Path             | `ovh/references/`                              |                        |
| Endpoint         | `/v2/location`, `/v2/<api>/reference/...`      |                        |
|                  | `/v1` routes of the same kind                  |                        |
| Authentication   | Yes                                            | OAuth2 service account |
| Change detection | Full download                                  |                        |

## Description

The reference routes that need no project nor IAM action. A new region or feature often
shows up here before any announcement.

- `/v2`: locations, including those **planned but not open yet**, OKMS regions and their
  secret and service key configurations, vRack Services regions and features, VMware
  Cloud Director regions, Anti-DDoS profiles, notification categories, managed backup
  vault regions, Managed CMS CMSes with their languages and PHP versions.
- `/v1`: dedicated server OS templates (with their end of install), vRack public routing
  regions, IP campuses, CDN points of presence, SSL Gateway zones, VMware commercial
  ranges, NetApp capabilities.

## Layout

```
ovh/references/v1/<route>.json
ovh/references/v2/<api>/reference/<route>.json
```

More information is available in the [OVHcloud API console](https://api.eu.ovhcloud.com/console/).
