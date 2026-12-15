---
title: OVHcloud OpenStack versions
identifier: ovh/openstack
provider: ovh
addedAt: 2026-12-08
link: https://www.ovhcloud.com/en/public-cloud/
---

# OVHcloud OpenStack versions Datasource

## Table of values

| Name             | Value                                          | Notes                                         |
| ---------------- | ---------------------------------------------- | --------------------------------------------- |
| Identifier       | `ovh/openstack`                                |                                               |
| Provider         | [OVHcloud](../../providers/ovh.md) | |
| Path             | `ovh/openstack/`                               |                                               |
| Endpoint         | `https://auth.cloud.ovh.net/v3/auth/catalog`, then the root of each public endpoint of the catalog | e.g. `https://compute.gra7.cloud.ovh.net/` |
| Authentication   | Catalog and reference lists                    | Version documents read without a token        |
| Change detection | Full download                                  |                                               |

## Description

The version document each OpenStack service of OVHcloud Public Cloud publishes at the
root of its endpoint (Glance's `/versions`, Swift's `/info`), for every service of every
region activated on the Public Cloud project of the radar. The regions and their
endpoints are discovered in the Keystone catalog of that project, read with an OpenStack
token of an OVHcloud OAuth2 service account; the version documents themselves are
public.

The catalog itself (`GET /v3/auth/catalog`) is kept too: the public endpoint of each
service type in each region, with the service name (`nova`, `ovpi3n`...). It also lists
the service types without version document (the S3 endpoints, AI Training).

Most services give the range of microversions they support. The highest one only grows
with a new OpenStack release: it tells which release each region runs, and shows an
upgrade the day it happens. Swift's `/info` gives its own version and the features of
the object storage.

With the same token, the reference lists of the services of each region:

| List | Service | Key |
| ---- | ------- | --- |
| `compute/extensions`, `network/extensions`, `volumev3/extensions` | Nova, Neutron, Cinder | alias |
| `compute/flavors` (public, with extra specs: CPU generation, bandwidth, GPUs, IOPS) | Nova | name |
| `compute/availability-zones`, `volumev3/availability-zones` | Nova, Cinder | zone |
| `network/availability-zones` | Neutron | resource/zone |
| `network/external-networks` (Ext-Net, Ext-Net-v6 with their subnets) | Neutron | name, then CIDR |
| `network/qos-policies` (shared: the bandwidth limits of the routers) | Neutron | name |
| `network/default-security-group-rules` | Neutron | direction, ethertype, protocol, ports, remote |
| `volumev3/types` (public) | Cinder | name |
| `image/stores`, `image/import-methods` | Glance | ID, method |
| `image/schema` (the properties of an image) | Glance | top-level field |
| `load-balancer/providers`, `load-balancer/flavors`, `load-balancer/availability-zones` | Octavia | name |
| `key-manager/secret-stores` | Barbican | name |
| `workflowv2/workflows` (public: OVHcloud's) | Mistral | name |

## Layout

```
ovh/openstack/catalog.json                          # {service type: {name, endpoints: {region: URL}}}
ovh/openstack/<region>/<service type>.json          # e.g. EU-WEST-PAR/compute.json
ovh/openstack/<region>/<service type>/<list>.json   # e.g. EU-WEST-PAR/network/external-networks.json
```

Keystone writes the project of the token in the URLs of Nova, Cinder and Swift
(`/v2.1/<ID>`, `/v1/AUTH_<ID>`): it is replaced by `{project_id}` in `catalog.json`, and
the catalog is not saved if any ID is left in it.

Each version file is the version document of the service as it answers it, without its
links; `object-store.json` is Swift's `/info`. Each list is `{key: item}`, without links,
project IDs (OVHcloud's own, on shared resources) and, for networks and subnets, their
revision number and update date.

## Excluded

- The regions not activated on the project: they are not in its catalog.
- In the catalog, the internal and admin endpoints (the same URLs as the public ones)
  and the IDs of the services and endpoints. The full catalog of the cloud
  (`/v3/endpoints`, `/v3/services`, with the URL templates) is not allowed to the token's
  role.
- The version documents of AI Training and of the S3 endpoints of the catalog: not
  OpenStack services, they have none.
- The Neutron lists in the regions whose Neutron lacks their extension (`qos`,
  `security-groups-default-rules`).
- Neutron's QoS rule types and service providers: these routes fail (HTTP 500) in most
  regions, though they announce the extensions.
- Manila (no right with the token's role; its extension list is empty), Mistral's
  actions (the route fails).
- The routes the token's role does not allow: Octavia's flavor capabilities, Placement,
  Keystone's regions and services, the services of vpn-gateway, the details of the QoS
  rule types, the encryption of the volume types.
- The default quotas: they vary from one account to another.
- The lists empty in every region tested: subnet pools, address scopes, Neutron flavors,
  Glance metadefs.
- The public images.

More information is available on the [OVHcloud Public Cloud website](https://www.ovhcloud.com/en/public-cloud/).
