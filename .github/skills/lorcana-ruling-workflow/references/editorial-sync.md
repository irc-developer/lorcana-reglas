# Mandatory editorial snapshot/index handoff

Execute as part of step 11 of the ruling transaction, after final local article,
indexes, tags and homepage validation, before remote stages or local completion.
The transaction authorizes this derived engine maintenance; do not ask for a new
request. Explicit restrictions prevail. Never invoke it during consulta, extraction
alone or an audit. No-op canonical verification still checks consistency.

## Scope and input

Resolve the engine via `LORCANA_RULES_ENGINE_HOME` or the sibling checkout, as in the
integration guide. Read its manage-lorcana-sources editorial maintenance section.
Keep the final reviewed export and its original manifest/evidence proof intact.
Do not rerun article export after incorporation or rewrite its proof to the new
snapshot. The sync receipt is separate from already reviewed `evidence.json`.

Use the exact final canonical article paths and changed companions from the current
transaction. Include both old and new paths for an authorized move/consolidation.
No global pending selection, private files, official documents, card records or
unrelated changes. Index/homepage/tag companions are guarded, not indexed as sources.
If an unrelated stale input prevents rebuilding, report it and keep this gate
pending; do not widen scope or accept a new official hash to make the check pass.

## Prepare, review and apply

Run the module from the engine root; the engine's `src` must be importable. Use the
actual local synchronization date, not the historical game event date. Reconstruct
these exact variables in a later shell invocation; do not rely on shell persistence.
Replace the example scope with the actual authorized paths before execution.

```powershell
$syncId = [guid]::NewGuid().ToString('N')
$manifest = Join-Path $engine 'knowledge/manifests/local.json'
$index = Join-Path $engine 'indexes/lorcana.sqlite'
$candidate = Join-Path $engine "knowledge/manifests/editorial-sync-$syncId.json"
$run = Join-Path $engine "staging/editorial-sync/$syncId"
$plan = Join-Path $run 'plan.json'
$result = Join-Path $run 'result.json'
$archive = Join-Path $run 'previous'
$scope = @(
    '01. Reglas/11. Casos de ejemplo y aclaraciones/11.0. Timing y Resolución/Nombre del caso.md'
)
$scopeArgs = @()
foreach ($path in $scope) { $scopeArgs += @('--path', $path) }
$common = @('--base-manifest', $manifest, '--wiki-root', $wiki, '--index', $index)
$syncDate = (Get-Date).ToString('yyyy-MM-dd')
Push-Location $engine
try {
    python -B -m tools.refresh_editorial_snapshot @common @scopeArgs --as-of $syncDate --out $candidate --report $plan
    if ($LASTEXITCODE -ne 0) { throw 'Editorial synchronization plan failed' }
} finally { Pop-Location }
```

Read the plan before application: exact requested paths, updated/add/retire entries,
companion exclusions, hashes, unchanged non-editorial metadata and version changes.
Retirements require the transaction's authorized deletion/move and canonical/history
evidence. Do not approve a broader plan or an unknown missing file. Then execute:

```powershell
Push-Location $engine
try {
    python -B -m tools.refresh_editorial_snapshot @common @scopeArgs --apply-plan $plan --archive-dir $archive --report $result
    if ($LASTEXITCODE -ne 0) { throw 'Editorial snapshot/index synchronization incomplete' }
} finally { Pop-Location }
```

## Required result and recovery

Require `status: synchronized` or `status: unchanged`, exact scope, manifest/index
hashes, source integrity and `content_verified: true`. Metadata/version checks
alone cannot certify a healthy index. Records must match the pinned sources
and FTS must agree with the content table; the engine checks a memory copy
without modifying a healthy active index. Missing/altered records or broken
FTS require a backed-up rebuild. Recheck `sources check-versions` and the target's current
wiki/case retrieval. `unchanged` must not rewrite a healthy pair. Same-day updates
use distinct deterministic versions. The engine verifies sources, builds a separate
index, checks the plan/current inputs, archives the old pair and installs only the
verified result. Do not substitute hand-written database/manifest edits.

Receipts must be outside source input roots, the backup tree, the reviewed plan/
candidate and both writer locks. Use a new result file; exclusive creation
prevents overwriting an artifact produced by another writer. The full set of
versions per path and the actual change report must match the reviewed plan.
Index rebuild and pair installation share the index writer lock; bypassing
writers trigger failure when detected between replacements. Recheck companions,
retired paths and the reviewed plan after installation before emitting success.
A detected change leaves closure pending and preserves concurrent data, even when
the installed derived pair is coherent. The lock coordinates engine writers; it
cannot impose exclusion on arbitrary direct filesystem writes.

A lock or stale plan requires diagnosis, not automatic deletion of someone else's
lock or retry with wider authority. A partial failure preserves local wiki edits,
the plan and available backups; declare this stage pending. The tool restores its
manifest after an ordinary index-install failure only when no concurrent edit would
be overwritten. Do not claim distributed atomicity or semantic review from this gate.

Store the receipt/backup paths in the engine transaction record and mention a blocker
in the final answer when relevant. They never enter the wiki commit or Publish
selection. This gate authorizes neither engine Git operations nor extra publication.
Proceed to step 12 only after success, subject to Iván's current remote restrictions.
