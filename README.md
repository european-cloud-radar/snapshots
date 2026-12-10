<p align="center">
  <img src="https://raw.githubusercontent.com/european-cloud-radar/.github/main/profile/logo.svg" alt="European Cloud Radar" width="120">
</p>

<h1 align="center">European Cloud Radar · snapshots</h1>

<p align="center">
  <b>See what European cloud providers ship, before they announce it.</b><br>
  Snapshots of their APIs, catalogs and references, taken every day<br>
  to spot new features and date releases to the day.
</p>

<p align="center">
  <a href="https://github.com/european-cloud-radar/snapshots/commits/main"><img alt="Last snapshot" src="https://img.shields.io/github/last-commit/european-cloud-radar/snapshots?label=last%20snapshot&color=ffcc00&labelColor=0b1f4b"></a>
  <a href="https://github.com/european-cloud-radar/snapshots/commits/main"><img alt="Snapshots per week" src="https://img.shields.io/github/commit-activity/w/european-cloud-radar/snapshots?label=changes&color=ffcc00&labelColor=0b1f4b"></a>
  <a href="#providers"><img alt="Providers" src="https://img.shields.io/badge/providers-4-ffcc00?labelColor=0b1f4b"></a>
  <a href="docs/datasources/index.md"><img alt="Datasources" src="https://img.shields.io/badge/datasources-11-ffcc00?labelColor=0b1f4b"></a>
</p>

<p align="center">
  <a href="docs/providers/ovh.md">OVHcloud</a> ·
  <a href="docs/providers/scaleway.md">Scaleway</a> ·
  <a href="docs/providers/hetzner.md">Hetzner</a> ·
  <a href="docs/providers/infomaniak.md">Infomaniak</a>
</p>

## Why

Providers often put a new API route, flavor, region or price online days before the
changelog or the blog post. Every change lands here as a small, timestamped git commit:
`git log` is the release feed, `git log -p` the release notes.

## Providers

| Directory      | Provider                                     | Datasources                                                         |
| -------------- | -------------------------------------------- | ------------------------------------------------------------------- |
| `ovh/`         | [OVHcloud](docs/providers/ovh.md)            | specs, labs, ai-endpoints, iam, references, public-cloud, openstack, catalogs |
| `scaleway/`    | [Scaleway](docs/providers/scaleway.md)       | API specs, references                                               |
| `hetzner/`     | [Hetzner](docs/providers/hetzner.md)         | API specs                                                           |
| `infomaniak/`  | [Infomaniak](docs/providers/infomaniak.md)   | API spec                                                            |

Each provider has one or more datasources: see [docs/datasources](docs/datasources/index.md)
for the full list and one page per datasource.

## Usage

The git history is the diff log. Each run commits only what changed, one commit per
datasource:

```
ovh/catalog: update at 2026-12-01T05:24Z
```

`init at` marks the first snapshot of a datasource. To follow a datasource or a single
file:

```sh
git log --oneline -- ovh/labs
git log -p -- ovh/specs/eu/v1/cloud.json
git log -S '"b3-8"' -- ovh/public-cloud
```

The files are written by a bot. Do not edit them by hand.

## Disclaimer

This repository is not affiliated with, endorsed by or maintained by any of the providers
it watches. The data belongs to each provider, is kept here only to track its changes over
time, and is not covered by any license of this repository. Refer to each provider for its
terms of use.
