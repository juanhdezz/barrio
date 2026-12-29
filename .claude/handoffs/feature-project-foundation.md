# Handoff: feature/project-foundation (2026-12-29)

## Done
- Repo initialised, conda `barrio_env`, pre-commit installed and passing.
- `docs/spec.md` (verbatim spec, formula symbols restored), `docs/data_availability.md`, `CLAUDE.md`.
- INE section population checked: 298 sections across the 13 municipalities.

- Initial commit on the feature branch; `main` and `develop` bootstrapped with an empty root commit.
- Base unit agreed: census section; municipality above; barrio only inside Granada city.
- GeoGranada PDF map (8 districts, 32 neighbourhood associations) in `data/raw/geogranada/`.

## Pending on the user
- Vector layer (Shapefile) of the neighbourhood association areas from GeoGranada.
- Review and merge of PR #1 (https://github.com/juanhdezz/barrio/pull/1) into `develop`.

## Next
- Indicator catalogue (15-25): source, native level, assignment method, direction, confidence.
- Download and inspect the remaining main sources.
