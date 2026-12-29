# Handoff: feature/indicator-catalog (2026-12-29)

## Done
- PR #1 merged into `develop`.
- `docs/indicator_catalog.md`: phase 1 = rent (P1, P2), distance to centre (10), stop distance (8),
  departures (9). The rest is phase 2.
- SERPAVI rent by 2021 census section checked (in `data/raw/serpavi/`).
- Metro GTFS received from the user and checked (in `data/raw/nap_aopandalucia/`).

## Status
- PR #2 (https://github.com/juanhdezz/barrio/pull/2) approved by the user for merge into `develop`.
- Architecture and data model are NOT decided. `docs/spec.md` section 8 is only a proposal.

## Next (new session, branch from `develop`)
1. Short design doc for phase 1 (`docs/architecture.md`): data model, pipeline stages, storage
   (files vs PostGIS), stack and dependencies. User approves before any code.
2. Then the first end-to-end slice: 2021 census sections + SERPAVI rent + test (294 sections, 272
   with a flat price) + HTML map.
- Proposed dependencies, not yet approved: geopandas, openpyxl, folium, pytest.
