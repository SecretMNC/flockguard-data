camdata 20261212-56d0eb3e2265 — 150,235 cameras (ODbL, © OpenStreetMap contributors)

FlockGuard camera dataset for the in-app updater (Settings → Routing options →
Driving → Camera avoidance → Camera data → Update). The app fetches from this
release unauthenticated:

    version.json                              updater manifest
    flockguard-camdata-20261212-56d0eb3e2265.sqlite.gz
                                              gzip transport (10.9 MB wire)
    ODBL_ATTRIBUTION.txt                      attribution + license
    FlockGuard-camdata-checksums.txt          sha256 of every asset above

- 150,235 ALPR/traffic cameras, 59 regions (US + Canada)
- raw SQLite: 31,158,272 B
- content sha256 (uncompressed): 56d0eb3e2265277712063cb5e98e96f29e33f1c7a8eff820a10e376e433bf36b
- License: ODbL-1.0 — © OpenStreetMap contributors
- Source: OpenStreetMap via Overpass API (surveillance:type=ALPR)

The extraction pipeline lives in the private code repo:
https://github.com/SecretMNC/flockguard