---
title: OVHcloud AI Endpoints
identifier: ovh/ai-endpoints
provider: ovh
addedAt: 2026-11-17
link: https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/
---

# OVHcloud AI Endpoints Datasource

## Table of values

| Name             | Value                                 | Notes |
| ---------------- | ------------------------------------- | ----- |
| Identifier       | `ovh/ai-endpoints`                    |       |
| Provider         | [OVHcloud](../../providers/ovh.md) | |
| Path             | `ovh/ai-endpoints/`                   |       |
| Endpoint         | `https://catalog.endpoints.ai.ovh.net` |       |
| Authentication   | No                                    |       |
| Change detection | Full download                         |       |

## Description

The models of the AI Endpoints catalog: the same models as the `/v1/models` route of its
OpenAI-compatible API, with more information. Each model has its price (EUR, including
audio and image models), availability, context, capabilities, version and **end of
life**.

Each model also publishes an OpenAPI spec (`/doc/<model>/openapi.json`), saved under
`openapi/`, with the model name replaced by `<model>` so that specs compare.

The root spec of the gateway in front of the models
(`https://oai.endpoints.kepler.ai.cloud.ovh.net/openapi.json`) is saved as
`openapi.json`: it holds every route, also those that no model's spec has.

## Layout

```
ovh/ai-endpoints/models.json
ovh/ai-endpoints/openapi.json
ovh/ai-endpoints/openapi/<model>.json
```

More information is available in the [AI Endpoints catalog](https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/).
