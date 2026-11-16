---
title: OVHcloud Labs
identifier: ovh/labs
provider: ovh
addedAt: 2026-11-16
link: https://labs.ovhcloud.com/en/
---

# OVHcloud Labs Datasource

## Table of values

| Name             | Value                            | Notes                          |
| ---------------- | -------------------------------- | ------------------------------ |
| Identifier       | `ovh/labs`                       |                                |
| Provider         | [OVHcloud](../../providers/ovh.md) | |
| Path             | `ovh/labs/`                      |                                |
| Endpoint         | `https://labs.ovhcloud.com/en/`  | HTML pages, no API             |
| Authentication   | No                               |                                |
| Change detection | Full download                    |                                |

## Description

Every Labs project: status (`coming-soon`, `alpha`, `beta`, `ga`), title, category,
access (`Early access`, `Open`), dates, description and call to action. A disabled
"Alpha opening in January 2027" button turning into a sign-up link shows up here.

Labs has no API: the project list and each project page are parsed.

## Layout

```
ovh/labs/projects.json
```

More information is available on the [OVHcloud Labs website](https://labs.ovhcloud.com/en/).
