# snapshots

Snapshots of the APIs, catalogs and references of European cloud providers, taken every
5 minutes to spot new features and date releases to the hour.

## Providers

| Directory      | Provider                                     | Datasources                                                         |
| -------------- | -------------------------------------------- | ------------------------------------------------------------------- |
| `ovh/`         | [OVHcloud](docs/providers/ovh.md)            | specs, labs, ai-endpoints, iam, references, public-cloud, catalogs |
| `scaleway/`    | [Scaleway](docs/providers/scaleway.md)       | API specs                                                           |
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
