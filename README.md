<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-perf — decode Linux `perf.data` profiles in SQL</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-perf/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-perf/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-perf/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-perf?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/perf/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-perf</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that decodes the Linux **`perf.data`** binary
profiling format into DuckDB tables — samples (with raw call chains), memory
mappings (with build-ids), comm records, event attributes, and capture metadata —
so SRE / observability teams can run **CI performance-regression gates** and bulk
profile analysis in SQL.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/perf/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'perf' AS perf (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-perf'
);

-- Read the capture-wide metadata (one row).
SELECT hostname, arch, nrcpus, perf_version, cmdline, total_events
FROM perf.main.meta('/data/perf.data');

-- List the events the capture sampled and how.
SELECT name, type, sample_period, sample_freq
FROM perf.main.events('/data/perf.data')
ORDER BY name;

-- The first ten samples with their raw call chains.
SELECT time, pid, ip, callchain
FROM perf.main.samples('/data/perf.data')
ORDER BY time
LIMIT 10;
```

## Documentation

- **[Orchard: vgi-perf — decode Linux `perf.data` profiles in SQL](https://query.farm/products/orchard/connectors/perf/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/perf/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make build      # the worker binary
make test       # unit tests + SQL tests
make test-sql   # DuckDB sqllogictest E2E over all transports
make lint       # rustfmt + clippy
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
