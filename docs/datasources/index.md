# Datasources

A datasource is one thing watched at one [provider](../../README.md#providers): an API spec, a
catalog, a list of references. Its identifier is the directory its files are written to,
and the prefix of its commits:

```
<identifier>: init at <date>     # first snapshot
<identifier>: update at <date>   # a change
```

Use the identifier to follow a datasource in the history:

```sh
git log --oneline -- ovh/iam
```

A datasource that cannot be read keeps its previous snapshot until the next successful
run.

## Supported datasources

| Identifier                                            | Provider                                   | Added      |
| ----------------------------------------------------- | ------------------------------------------ | ---------- |
| [`hetzner`](hetzner.md)                               | [Hetzner](../providers/hetzner.md)         | 2026-11-24 |
| [`infomaniak`](infomaniak.md)                         | [Infomaniak](../providers/infomaniak.md)   | 2026-11-24 |
| [`ovh/ai-endpoints`](ovh/ai-endpoints.md)             | [OVHcloud](../providers/ovh.md)            | 2026-11-17 |
| [`ovh/catalog`](ovh/catalog.md)                       | [OVHcloud](../providers/ovh.md)            | 2026-12-01 |
| [`ovh/commercial-catalog`](ovh/commercial-catalog.md) | [OVHcloud](../providers/ovh.md)            | 2026-12-01 |
| [`ovh/iam`](ovh/iam.md)                               | [OVHcloud](../providers/ovh.md)            | 2026-11-17 |
| [`ovh/labs`](ovh/labs.md)                             | [OVHcloud](../providers/ovh.md)            | 2026-11-16 |
| [`ovh/openstack`](ovh/openstack.md)                   | [OVHcloud](../providers/ovh.md)            | 2026-12-08 |
| [`ovh/public-cloud`](ovh/public-cloud.md)             | [OVHcloud](../providers/ovh.md)            | 2026-11-17 |
| [`ovh/references`](ovh/references.md)                 | [OVHcloud](../providers/ovh.md)            | 2026-11-17 |
| [`ovh/specs`](ovh/specs.md)                           | [OVHcloud](../providers/ovh.md)            | 2026-11-16 |
| [`scaleway`](scaleway.md)                             | [Scaleway](../providers/scaleway.md)       | 2026-11-19 |
| [`scaleway/references`](scaleway/references.md)       | [Scaleway](../providers/scaleway.md)       | 2026-12-10 |

## Page layout

Each datasource page follows the same structure:

- front matter: `title`, `identifier`, `provider`, `addedAt`, `link`;
- **Table of values**: identifier, provider, path, endpoint, authentication, change
  detection;
- **Description**: what the datasource holds and why it is worth watching;
- **Layout**: the files, one line per pattern;
- **Excluded**: what is left out on purpose, when anything is.
