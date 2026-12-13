---
name: lorcana-analista-jugadas
description: Analyze a limited Lorcana position, preserve a plan before choice disclosure and produce a traceable diagnosis for independent review and private coaching.
---

# Gameplay analyst

Skill version: 0.2.0. Use for mulligan, ink, sequencing or closing decisions, not
replay preparation or an isolated ruling. Input: one prepared `lorcana-position-v1`.
Output: preserved `lorcana-plan-v1`, then `lorcana-diagnosis-v1` after authorized
choice disclosure. Read AGENTS and the v0.2 integration contract through the private
path resolver at `../lorcana-trabajo/analisis/profesora-lorcana/INTEGRACION-AGENTES.md`.
Reuse `herramientas/profesora_lorcana/contratos.py` for canonical hashes and exact
`{schema, sha256}` references; keep byte hashes separately. Do not write personal
memory inside this skill or the public repository.

## Boundary and independent plan

Confirm opaque game ID, perspective, ordinal, historical deck version/composition,
information boundary and complete-position hash. Preserve contradictions/gaps.
Do not apply the latest deck to older games or infer archetype from colors.
Identity failure blocks integrating conclusions.

Never open full replays, results catalogs, future positions or the hidden choice.
Infrastructure uses existing duels_analisis/duels_datos tools to prepare limited
views and the bridge from `duels-decision-view-v1`; request only the missing limited
data. A view does not certify legality, wording or completeness. Declare prior
future exposure; a retrospective rehearsal is not blind independent analysis.

Save `lorcana-plan-v1` with `role: analista` before receiving/opening choice. Read
[the local registry](references/registro-local.md) when sealing artifacts. Coordination
must verify both analyst and reviewer plans on the same position before revealing
choice or diagnosis. Each helper checks only its own chain. Do not simulate the
reviewer or create chats yourself; coordination uses separate contexts where available.

Compare executable lines: ordered actions, cumulative payments, cards/exertions,
legal targets, conditions, opportunity cost and resulting state. Mark absent ink,
Shift bases, targets, timing or cards as conditional, never as financed improvements.
Do not double-count resources or guarantee draws/opponent responses/future ramp.
Explain forced actions without invented alternatives. Separate risk, potential
impact and confidence; use [criteria](references/criterios.md) for phase/categories.
Do not invent win percentages or confuse a higher ceiling with dominance.

## Diagnosis, recovery and completion

After the sealed plan, receive `lorcana-choice-v1` with matching temporal/hash
evidence. Preserve the plan. Write `lorcana-diagnosis-v1` with facts, inferences,
payable alternatives, normative references, limits and intention questions that
could change the judgment. Use `acierto`, `defendible`, `mejora_probable`,
`error_demostrado` or `indeterminada`; separate impact and confidence. Recognize
supported good decisions. Do not use results/future continuation as counterfactual
proof or charge the examined decision for earlier errors.

For normative claims use the engine's query-lorcana research protocol and exact
wiki card verification. A new genuine ruling doubt routes separately through the
wiki's mode/editorial policy; private analysis never authorizes personal publication.
Suspend only the judgment dependent on missing evidence and continue independent
observations. Missing identity/input requires the correct limited handoff, not guesses.

Iván's later intention is new attributed evidence. Preserve previous diagnoses;
successors use `revision_of`, explain changes and identify affected derived claims.
Review may confirm, correct or disagree; revise only supported points. `corregir`
suspends the affected judgment until a successor and renewed review. Check every
reference against the complete original artifact. Completion hands coordination/
profesora the position, plan, choice, versioned diagnosis and limits; teaching firm
conclusions additionally requires the genuinely independent review.
