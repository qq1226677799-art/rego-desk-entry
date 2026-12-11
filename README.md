# Rego in JavaScript — desk round entry

Entry for make.fun bounty `desk-spec-rego-20261211` ($250 over 50 places, entries close 2026-12-18 12:00 UTC / 20:00 Beijing).

This entry is exactly the kit starter: one `DESK.json` naming campaign `spec-rego`, plus this README and LICENSE. The entry carries no work — points come from leaves built on the campaign desk while the round is open.

Status at build time (2026-12-11 ~12:10 Beijing): the round had NOT opened yet (`acceptingSubmissions: false`, opens 12:00 UTC / 20:00 Beijing Dec 11) and the campaign repository / head had not been published, so no leaf could be built yet. First landing is leaf group G01 (public API, lexer, parser, program, evaluation core, result set) — every other leaf builds on it.

To join once open (needs @lucky-3's make.fun API key / signed session in the parent's browser): `node cli/makefun.mjs desk join --campaign spec-rego` from the unpacked kit, then `makefun desk next --campaign spec-rego` to see the open unit and head, then build G01 leaves.
