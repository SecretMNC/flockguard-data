# flockguard-data — FlockGuard camera dataset (data only)

Public, data-only distribution point for the [FlockGuard](https://github.com/SecretMNC/flockguard)
in-app camera dataset. **No code lives here** — the app and the data pipeline
are in the private `SecretMNC/flockguard` repository.

The FlockGuard app's Camera-data **Update** button downloads from this
repository's latest release with zero authentication:

```
https://github.com/SecretMNC/flockguard-data/releases/latest/download/version.json
https://github.com/SecretMNC/flockguard-data/releases/latest/download/<file_gz from version.json>
```

## What is published

Each dataset release contains:

| Asset | Notes |
|---|---|
| `version.json` | updater manifest: `version`, `content_sha256` (of the *uncompressed* dataset), `file`, `file_bytes`, `total_cameras`, `build_date`, `file_gz`, … |
| `flockguard-camdata-<version>.sqlite.gz` | gzip transport of the dataset — what the updater downloads and decompresses on the fly |
| `ODBL_ATTRIBUTION.txt` | attribution + license text (also copied on-device at install time) |
| `FlockGuard-camdata-checksums.txt` | sha256 of every asset above |

The updater verifies the sha256 declared in `version.json` against the
decompressed dataset before installing it atomically; a mismatch is rejected
and any previously installed dataset keeps working.

## Current dataset

- **version:** `20261212-56d0eb3e2265`
- **cameras:** 150,235 (59 regions, US + Canada)
- **raw size:** 31,158,272 B (SQLite) · **content sha256:** `56d0eb3e2265277712063cb5e98e96f29e33f1c7a8eff820a10e376e433bf36b`

## Provenance & license

The dataset is a derivative database of OpenStreetMap data, extracted via the
public Overpass API (`surveillance:type=ALPR` points/ways, scoped to US +
Canada ISO 3166-2 areas, deduplicated and validated). It is licensed under the
**Open Data Commons Open Database License (ODbL) v1.0** — © OpenStreetMap
contributors. Full attribution and derivative-work notes:
[`ODBL_ATTRIBUTION.txt`](ODBL_ATTRIBUTION.txt) (shipped with every release).

The extraction pipeline (camdata) lives in the private `SecretMNC/flockguard`
repository; this repo exists only to serve the finished, checksummed dataset
so the app can update without any authentication or configuration.

- App + code: https://github.com/SecretMNC/flockguard (private)
- OSM attribution: https://www.openstreetmap.org/copyright
- ODbL 1.0: https://opendatacommons.org/licenses/odbl/1-0/