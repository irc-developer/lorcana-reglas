---
name: lorcana-obsidian-links
description: Verify internal wiki destinations and exact external card images.
---

## Cards

Use `[Name - Subtitle](verified_Lorcast_image_URL)` for reader card links. Verify
the full local set record first; extensive set records stay local, outside Publish.
Obtain `image_uris.digital.large` from the exact Lorcast API record or
`.github/planes/mapa-cartas-lorcast.json`, preserving its update parameter. Never
construct a URL from a name/ID or take the first ambiguous hit. Match name, subtitle,
set, language and printing; verify translation correspondence and label language.
Missing coverage requires an explicit unresolved exception, never another printing.
Consulta does not write maps/caches. Reuse downloaded data for at least 24 hours,
space API requests 50–100 ms and query only needed sets/cards. Check images during
set maintenance or broken-link repair, not on every article read. General attribution
lives in `Empecemos.md`; do not add API implementation details to each case.

## Rules and articles

Always use internal Obsidian wikilinks or Markdown note paths between wiki notes,
never Publish/custom-domain URLs: graph/backlinks depend on internal destinations.
Public URLs belong only in publication evidence/external handoffs. Resolve the
exact existing destination before export. Prefer simple names when unique; use
full vault paths without anchors to disambiguate. Avoid rule anchors when a file
link suffices. Use Spanish visible labels and verify the referenced section/heading
and permitted numbered range. An unknown destination blocks closing the edit.
External official-source links and verified card images remain external.
Use fixed zone terminology from source scope. Do not introduce forbidden authority.
Apply file-hygiene guidance for encoding/structure problems.
