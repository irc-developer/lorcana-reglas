---
name: lorcana-ruling-workflow
description: Complete a Disney Lorcana ruling and its mandatory editorial transaction, including validated staging, canonical article, indexes and authorized selective publication.
---

# Unified ruling transaction

## Contract and permissions

Input: a `documenta:` request or ordinary rules question selected by AGENTS and
lorcana-consulta-rapida, with confirmed facts, date and scope. Output: supported
ruling, reviewed canonical article, synchronized companion files and verified
remote results or precise pending stages. Research, article, indexes, homepage,
validation, scoped engine snapshot/index synchronization, commit/push and
selective Publish are one mandatory transaction owned
by the main agent. Do not select its mandatory steps as optional separate skills.

Iván has standing authorization for the scoped editorial commit, push and selective
Obsidian Publish when a documented ruling changes files. Do not ask again. Later
restrictions prevail: a local-only instruction permits local work but prohibits
the restricted remote steps; `consulta:` or explicit no-edit requests are read-only.
An architecture task or audit never activates this transaction by itself. Uncertain
evidence or a missing automatic skill selection is not a technical edit blocker.
Never publish other pending vault changes, prior unrelated commits or private data.
The authorized editorial transaction includes synchronization of its exact wiki
paths into the engine snapshot/index, without a second maintenance request.
Local-only work still completes this derived local stage unless expressly
restricted. It grants no engine Git or publication authorization.

## Required references

Resolve the engine through [integration](../../lorcana-rules-engine.md) and load
its query-lorcana and author-lorcana-articles skills. Research uses the engine's
single protocol and recovery; the wiki owns its canonical article and conventions.
Use [source scope](../../instructions/lorcana-scope.instructions.md),
[clarification](../../instructions/lorcana-question-clarification.instructions.md),
[card verification](../../instructions/lorcana-card-verification.instructions.md),
[deduplication](../../instructions/lorcana-case-dedup.instructions.md),
[case writing](../../instructions/lorcana-case-writing.instructions.md),
[tags](../../instructions/lorcana-case-tags.instructions.md),
[Obsidian links](../../instructions/lorcana-obsidian-links.instructions.md) and
[file hygiene](../../instructions/lorcana-file-hygiene.instructions.md) for the
steps they govern. Load timing/draw references when relevant. These are required
supporting procedures, not alternative workflows. At local closure, read and
execute [the mandatory snapshot/index handoff](references/editorial-sync.md);
its execution is required by this workflow, not an optional skill selection.

## Mandatory ordered execution

1. Establish the exact question, cards/printings, initial state, choices, resources,
   event sequence, format and date. Inspect Git before edits and keep an explicit
   transaction path list. Ask only for a critical missing fact that changes the result.
2. Execute the engine's query-lorcana research protocol, including premise checks,
   full official passages, applicable errata/clarifications, counterevidence and
   sufficiency. Use the selected English original and its registered extraction;
   find the equivalent Spanish rule note. Do not substitute wiki cases for official
   authority. Direct canonical-source recovery can resolve a ruling while a failed
   deterministic editorial gate remains explicitly pending.
3. Verify full exact card text in `02. Listado de Cartas/` set records, cross-check
   engine identities and effective official errata. For readers use the exact
   Lorcast `image_uris.digital.large` URL from its API or verified map, including
   update parameter; do not construct URLs or link public set-record headings.
4. Establish the technical ruling, ordered events, triggers, bag and game state
   checks where applicable. Keep exact supporting references for decisive claims;
   unresolved decisive evidence cannot become a settled ruling or ready article.
5. Discover duplicates using `wiki existing`, `wiki related`, `cases search` and
   `wiki discover`, plus the whole section 11, likely subfolder and manual index.
   Search cards, mechanics, concepts, tags and normative outcome in both languages.
   Read candidates completely; lack of an automated match does not prove uniqueness.
6. Revise the best canonical article for the same interaction/concept. Create a
   new case only for a material conceptual difference. Consolidate overlapping
   material in its canonical destination rather than adding another duplicate.
7. Stage through the engine's author-lorcana-articles and `article stage` under
   engine `staging/`, with adjacent exact evidence and discovery/publication checks.
   Follow the live case template in `01. Reglas/11. Casos de ejemplo y aclaraciones/`:
   question, answer, references and tags, without YAML frontmatter. Integrate
   confirmed facts. Add examples/sequences only when they clarify a distinct issue.
   Keep research logs, hashes, screenshots and technical incidents out of public prose.
8. Perform semantic and editorial review against full evidence: claims, scope,
   sequence, cards, terminology, Spanish, tags, links and contradictions. Use an
   isolated reviewer when available and beneficial; otherwise perform a dedicated
   pass and label it accurately, never as independent. Record `investigated`,
   `validated`, `reviewed`, `ready` using the engine; run `article validate` and
   `article export`. Changed text/evidence requires renewed investigation/review.
   Integrate only the reviewed exported bytes in the verified canonical wiki path;
   the authorized local handoff can use save-lorcana-articles. If the live original
   changed since staging, reconcile and review again, never overwrite blindly.
9. Synchronize every affected manual index, especially section 11's
   `ÍNDICE - Casos de ejemplo y aclaraciones.md`: exact unique destination, ordering,
   numbering, subsection/total counts, statistics, thematic references and date.
   Compare entries to actual files. Validate tags against `Registro de Tags - Master List.md`;
   add necessary new tags in the same transaction, preserving ordering/counts.
10. For a new/materially changed article update the existing visible line in
    `Empecemos.md` to the actual local date, `*Última actualización dd/mm/aa*`.
    Do not fabricate a change when already current or no article changed materially.
11. Validate the entire transaction: scoped diff, article versus ruling, live
    template/no frontmatter, tag registry, exact internal note destinations, official
    sources and evidence, unique index entries/counts/dates, homepage date,
    Markdown/UTF-8 and absence of unrelated edits. Run existing relevant validators.
    Engine mechanical checks complement, never replace, semantic review.
    **Before step 12 or local completion**, execute the mandatory
    [snapshot/index handoff](references/editorial-sync.md) for the exact final
    article and companion paths. Review its plan and apply it through the
    engine tool; require a verified `synchronized` or `unchanged` receipt
    with `content_verified: true`, including canonical records and FTS checks.
    Check the original official evidence is unchanged, current scoped wiki
    records resolve and the index matches its manifest. Do not silently include
    unrelated edits. A failure leaves synchronization pending and blocks
    transaction completion and remote stages; preserve the local article.
    Keep backups/receipts under engine staging, outside the wiki commit/Publish
    selection and outside already reviewed evidence. Do not rerun export or
    rewrite its historical proof merely because the snapshot advanced.
12. Inspect Git status and branch remote. Commit only this transaction's files and
    hunks; preserve pre-existing changes even in companion files. Push to its
    unambiguous configured remote and verify that it contains the commit. No force
    push or unrelated previous commits. On authentication, conflict or destination
    failure preserve local work and exact error; do not claim remote completion.
13. Use [selective Publish](../../../herramientas/publicar_obsidian/README.md) with
    the pushed commit hash and one explicit `--archivo` per changed authorized path
    in that commit: articles, relevant indexes, homepage/tag registry only. If a
    file contains previous unrelated edits, isolate transaction content before
    publishing the whole file. Review the plan, run `--comprobar`, then `--aplicar`.
    The tool verifies commit/content/vault and calls `publish:add path=...`.
    Never use `publish:add changed`, global upload, deletion or mass synchronization;
    never expand scope through links or global pending state. Confirm selected
    paths are no longer pending and open each article's canonical public URL to
    verify its actual content. Retain the report and exact published/pending paths
    on partial failure; an HTTP response or guessed URL is insufficient.
14. Respond in Spanish with the concise ruling and necessary sequence/references,
    each created/updated/verified canonical path, verified pushed commit hash/link
    and article public URL when applicable. Explicitly identify restrictions or
    verified blockers and their pending stages, including snapshot/index sync.
    Never invent completion evidence.

## Recovery and completion

The engine owns retrieval recovery. A Git/Publish failure limits that stage and
does not invalidate independent research/drafts. Preserve reviewed work and the
exact transaction selection for resumption. Do not mark missing evidence as a
technical publication failure or reset staging merely to bypass a gate.

If Iván requests local-only work, complete authorized edits, validations and
scoped snapshot/index synchronization, then omit
only restricted remote stages and report local completion and pending effects.
If editing is explicitly prohibited, resolve with sufficient evidence without files.
For a verified technical blocker record the failing check/error and precise stage;
continue unaffected work and report an incomplete transaction.

Close only after all applicable gates pass, or with the precise explicit restriction
or verified blocker. If the canonical article is already correct and complete,
verify deduplication, indexes, relevant date and snapshot/index consistency
without rewriting unchanged engine artifacts or making artificial edits, empty
commits or publishing older pending changes. An instruction workflow is not an
atomic distributed transaction: partial failures must remain visible.
