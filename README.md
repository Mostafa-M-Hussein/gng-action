# Ganglia Diagrams Action

[![Marketplace](https://img.shields.io/badge/Marketplace-ganglia--diagrams-gray?logo=github)](https://github.com/marketplace/actions/ganglia-diagrams)
[![License](https://img.shields.io/badge/license-MIT-gray)](LICENSE)

Renders **architecture**, **hotspots**, **ER**, **dependency**, **dead-code**, **route map**, **languages**, **user flow**, **system design**, and **AI flow** diagrams for your repository on every push, then uploads them to your project's diagrams workspace on [ganglia.dev](https://ganglia.dev).

Each subsequent run appends a new historical snapshot so you can scroll through how the codebase evolved.

## Quick start

Create a workflow at `.github/workflows/ganglia-diagrams.yml`:

```yaml
name: Ganglia diagrams

on:
  push:
    branches: [main, master]

jobs:
  diagrams:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - uses: ganglia-tools/gng-action@v1
        with:
          license-key: ${{ secrets.GANGLIA_LICENSE_KEY }}
```

Add `GANGLIA_LICENSE_KEY` to your repository's secrets (Settings → Secrets and variables → Actions). Get a key at https://ganglia.dev.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `license-key` | yes | — | Ganglia license key. Store as a repository secret. |
| `api-base` | no | `https://api.ganglia.dev` | Override the API base URL for self-hosted deployments. |
| `working-directory` | no | `.` | Path to the repo root if it isn't the workspace root. |
| `index-timeout-seconds` | no | `45` | Max time to spend indexing before rendering. Raise for large repos. |
| `gng-version` | no | `latest` | npm dist-tag or exact version (e.g. `0.9.110`). |

## What gets uploaded

Ten diagram views per project, all derived from the indexed call graph or your repo tree:

| View | What it shows |
|---|---|
| `architecture` | Module-level call graph |
| `hotspots` | Top-50 most-called functions and their callers |
| `er` | Entity-relationship diagram from SQL migrations |
| `dependency` | Module-level import / call dependency graph |
| `deadcode` | Functions with zero callers, grouped by module |
| `routemap` | HTTP routes → handlers → downstream callees |
| `languages` | Bytes-per-language pie across the project tree |
| `userflow` | Page-to-page link graph from the frontend |
| `systemdesign` | Services + `depends_on` from `docker-compose.yml` |
| `aiflow` | MCP tool surface clustered by domain |

Browse the latest plus the full version history at:

```
https://ganglia.dev/dashboard/diagrams?key=<your-project-key>
```

## How it works

1. Install `@ganglia/cli` from npm.
2. Run `gng watch` in the background to populate the local index. Poll `gng stats` until the graph reaches steady state (or `index-timeout-seconds` elapses).
3. Stop the watcher.
4. Run `gng diagrams`. The CLI reads `GNG_LICENSE_KEY` from the action's environment and POSTs each rendered view to `${api-base}/project/<key>/diagrams`.

No `gng login` step required — license-key auth is honored via environment variable.

## Larger repos

If `gng stats` reports the graph is still growing when `index-timeout-seconds` elapses, raise it:

```yaml
- uses: ganglia-tools/gng-action@v1
  with:
    license-key: ${{ secrets.GANGLIA_LICENSE_KEY }}
    index-timeout-seconds: '180'
```

Index time scales with file count; the default of 45 seconds covers projects up to ~5K files.

## Pinning the gng version

The action installs `@ganglia/cli@latest` by default. To pin:

```yaml
- uses: ganglia-tools/gng-action@v1
  with:
    license-key: ${{ secrets.GANGLIA_LICENSE_KEY }}
    gng-version: '0.9.110'
```

## License

[MIT](LICENSE)
