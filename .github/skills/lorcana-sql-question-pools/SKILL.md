---
name: lorcana-sql-question-pools
description: Draft and validate Disney Lorcana exam question pools and convert them into complete SQL seeds with questions, answers and rule relations.
---

# Lorcana question pools

Input: requested sources/articles/cases, count, topic, category, difficulty and type.
Output: validated editorial questions or complete copyable SQL for `Preguntas`,
`OpcionesRespuesta`, `PreguntaReglas`; never execute SQL or modify another project
without authorization. Read AGENTS. This is a question-authoring request, not
automatic wiki publication. Verify all normative answers with the engine's
query-lorcana protocol, including counterevidence and exact effective rule version.
Source articles are leads, not proof. Unresolved claims stay pending, not SQL.

For a base-rule pool stay within the permitted official English/Spanish rule
corpus; exact card questions additionally verify the local set record. Apply the
wiki's scope exclusions. Never invent catalog literals/keys/categories. If the
exact `PreguntaReglas.TipoVinculo` value cannot be verified in the repository or
Iván's instructions, ask before producing executable final SQL.

Read [editorial guidelines](references/editorial-guidelines.md),
[SQL template](references/sql-output-template.md) and
[workflow architecture](references/workflow-architecture.md) only for their relevant
phases. Use the complete live `plantilla_pregunta.sql`, not an obsolete reduced seed.
Respect exact fields, keys and insertion/link order in those references.

## Draft before SQL

Extract or minimally clarify requirements. Infer editorial category/type/difficulty
only when not fixed and supported by content. Create an intermediate question with
`Texto`, `Tipo`, `Categoria`, `Dificultad`, `Puntuacion`, `ReferenciaRegla`,
`Explicacion`, `NotaPedagogica`, and `Opciones` (`Orden`, `Texto`, `EsCorrecta`).
Do not convert a candidate that cannot satisfy that contract. Link at least one
verified principal rule and a secondary only when useful.

Categories: `Reglas Basicas`, `Mecanicas de Juego`, `Cartas y Personajes`,
`Torneos y Competitivo`. Difficulties: `FACIL`, `MEDIA`, `DIFICIL`, `EXPERTO`.
Default points respectively 1, 2, 3, 4; `Activa=1`, `FechaModificacion=NULL`,
`ImagenUrl`/`ImagenDescripcion=NULL` unless supplied/requested otherwise.
The legacy seed example `VersionesReglamento.Codigo=2.1.0` is historical, not a
current normative default: resolve the requested/effective version and confirm
the target database's matching code. Never label current questions as an old edition.

Calibrate difficulty by actual reasoning: direct definition/isolated keyword is
usually FACIL, common confusion or simple interaction MEDIA, several simultaneous
restrictions/sequences DIFICIL, deep system/GSC/arbitration interaction EXPERTO.
Do not inflate difficulty merely because a keyword is technical.

## Validate and complete

Check semantic duplicates within the batch, category/difficulty coherence,
central explanatory value and sufficient real references. Prefer useful distinctions
between permission/obligation/restriction, timing, legality and interaction outcomes.
Avoid opinions, absurd distractors, disconnected subquestions and absent facts.

- `OPCION_UNICA`: 3–5 plausible options, exactly one correct.
- `VERDADERO_FALSO`: exactly `Verdadero` and `Falso`, one correct; difficulty comes
  from the rule rather than obscure language.
- `MULTIPLE`: at least four options when reasonable; multiple correct only when
  the question needs them, with a coherent single concept.
- `ORDENAR`: real sequence steps with an objectively supported order and explanation.

After normative/editorial checks, generate the full seed according to references.
Deliver SQL blocks ready to copy/save or only the requested editorial draft. If
requested, precede with scope, difficulty distribution, normative basis and blockers.
Do not claim database execution. Exact card images follow the verified Lorcast
link guide; local set records remain verification evidence, not public catalog links.
