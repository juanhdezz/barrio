# Barrio Vivo

Territorial intelligence for Granada and its metropolitan area. Personal project.

- Product definition: `docs/spec.md`. Data sources and granularity: `docs/data_availability.md`.
- Conda environment: `barrio_env`.
- Docs are written in Spanish; code, identifiers and commits in English.

## Territorial units

Census section is the base unit, municipality the level above. Barrio exists only inside Granada city.

## Invariants

- Never present a municipal (or station, or coarser) value as a measurement of a smaller zone.
- Keep the habitability index (objective, public method) separate from personal affinity.
- Every indicator declares source, date, native level, assignment method, direction and confidence.
- No ML where a transparent algorithm answers the question.
- Do not state what a source provides unless it was checked against that source; mark the rest unverified.
