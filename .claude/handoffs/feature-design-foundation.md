# Handoff: feature/design-foundation (2026-12-29)

## Done
- `docs/design_requirements.md` (simplicity, UI rules from the X video part 1, HIG, scraping limits).
- CLAUDE.md points to it. PR #2 merged earlier.

## Status
- Skills: impeccable (user scope), unslop and agent-skills (project scope, `.claude/settings.json`). They load in a new session.
- Review and merge of this branch's PR into `develop`.

## Next
1. New session; confirm the skills are listed.
2. Architecture and data model, in plan mode, consulting the `advisor` subagent. Start from the
   minimum and justify each addition against phase-1 scale (about 300 sections, 26 metro stops plus
   bus stops, one walk network). Compare with spec section 8. User approves before any code.
3. First slice: 2021 sections + SERPAVI rent + test (294 sections, 272 with a flat price) + map.
