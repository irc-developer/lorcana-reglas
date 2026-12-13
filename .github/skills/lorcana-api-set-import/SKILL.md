---
name: lorcana-api-set-import
description: Check a requested set in lorcana-api or import its complete card records into the local verification corpus; never use community data as normative authority.
---

# Lorcana API set import

Input: exact set number and check/import scope. Output: observed availability or a
complete local set article matching existing records, with source/count checks.
Read AGENTS first. Availability checks are read-only; importing requires the
requested write scope, never a rules question or consulta. This skill maintains
community card records, not the engine manifest/index or official text authority.

1. Check `https://api.lorcana-api.com/sets/all` for the actual `Set_Num`; never infer
   existence from `/cards`. Retain `Name`, `Set_ID`, `Set_Num`, `Cards`. If absent,
   stop with the observed result; do not invent a set/article. `displayonly` may
   reduce availability output, never omit fields needed for final records.
2. Fetch `https://api.lorcana-api.com/cards/fetch?search=Set_Num=<number>&pagesize=500`;
   `search=Set_ID=<code>` is the alternative exact filter. Compare returned count
   with `Cards`; paginate until complete. Network/coverage failures leave import
   pending, never silently write a partial set as complete.
3. Sort by `Card_Num`, follow the current `02. Listado de Cartas/` set pattern and
   create the requested new article without overwriting existing canonical work.
   Use set heading, one `##` per card, cost/type/color/inkability/rarity, character
   strength/willpower/lore only as applicable, set/image, ability block when
   `Body_Text` exists and `---` separators. Preserve readable multiline body/flavor.
   Useful fields also include `Name`, `Cost`, `Type`, `Color`, `Inkable`, `Rarity`,
   `Strength`, `Willpower`, `Lore`, `Flavor_Text`, `Image`, `Set_Name` and `Set_ID`.
4. Inspect Git/unrelated edits, validate counts and visual Markdown against the live
   pattern. Review `Empecemos.md` under the import's existing date convention,
   preserving its actual `*Última actualización dd/mm/aa*` spelling and format.
   Report observed source/counts, changed paths and unresolved issues.

Long set records remain local and excluded from Publish; do not recreate a public
set catalog. For rules articles verify exact Lorcast image correspondence using
the link guide. API/Lorcast data does not supersede official errata. Normative
questions use engine query-lorcana and the wiki's separate mode/transaction policy.
Source/index updates use manage-lorcana-sources separately, never silent rebuilds.
