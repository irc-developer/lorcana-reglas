# Guía editorial para pools SQL de preguntas de Lorcana

## Fuente estructural obligatoria

La salida debe seguir la estructura completa de la plantilla SQL del repositorio. Cada pregunta incluye tres capas:

1. `Preguntas`
2. `OpcionesRespuesta`
3. `PreguntaReglas`

No usar el formato antiguo de solo `Preguntas` + `OpcionesRespuesta` cuando el usuario pida un seed nuevo basado en la plantilla vigente.

## Fuentes normativas permitidas

- Para preguntas de reglas base, usar únicamente `01. Reglas` y `01.1.a Official English Reference – Unmodified`.
- `01.1.a Official English Reference – Unmodified` es la autoridad normativa primaria.
- `01. Reglas` se usa para citar y redactar en castellano dentro del mismo alcance.
- Si una pregunta depende del texto exacto de una carta, verificarlo en la sección `02. Listado de Cartas`, usando el archivo del set correspondiente.
- No usar `02. Habilidades de las cartas_OLD`, `20. Reglas CR 1.X`, `Unifica`, recopilaciones auxiliares ni materiales legacy.
- Si el dato editorial o normativo no puede sostenerse con esas fuentes permitidas, detener el trabajo y pedir precisión al usuario antes de emitir SQL final.

## Estructura mínima por pregunta

### 1. Cabecera editorial

Mantener comentarios equivalentes a:

- título interno o resumen,
- tipo,
- dificultad,
- categoría,
- referencia editorial,
- regla principal sugerida.

### 2. Insert en Preguntas

Campos obligatorios:

- `Texto`
- `TipoPreguntaId`
- `DificultadId`
- `CategoriaId`
- `Explicacion`
- `ReferenciaRegla`
- `ImagenUrl`
- `ImagenDescripcion`
- `Activa`
- `Puntuacion`
- `FechaCreacion`
- `FechaModificacion`

Patrones obligatorios:

- Resolver ids con subconsultas por clave o nombre.
- Proteger duplicados con `WHERE NOT EXISTS` por `Preguntas.Texto`.
- En altas iniciales usar `FechaModificacion = NULL`.

## 3. Inserts en OpcionesRespuesta

Reglas:

- Cada opción se inserta con `PreguntaId` resuelto por el `Texto` exacto.
- Cada opción usa su propio `WHERE NOT EXISTS` por `PreguntaId` + `Orden`.
- `Orden` debe ser correlativo desde 1.
- `Explicacion` de opción puede ir en `NULL` si no aporta valor.

Recuento orientativo:

- `VERDADERO_FALSO`: 2 opciones.
- `OPCION_UNICA`: normalmente 4 opciones.
- `MULTIPLE`: normalmente 4 o 5 opciones.
- `ORDENAR`: una opción por cada paso de la secuencia.

## 4. Inserts en PreguntaReglas

Reglas:

- Cada vínculo debe resolver `ReglaId` por `NumeroOficial` y `VersionReglamentoId`.
- `VersionReglamentoId` debe resolverse por `VersionesReglamento.Codigo`.
- Resolver la edición efectiva solicitada y confirmar el código correspondiente en la base destino. `2.1.0` es un ejemplo histórico, no un valor vigente por defecto.
- Proteger duplicados con `WHERE NOT EXISTS` por `PreguntaId` + `ReglaId`.

Convención editorial:

- Incluir al menos una regla principal.
- Incluir segunda regla cuando realmente complemente la justificación.
- `Prioridad` debe reflejar qué regla sostiene el núcleo de la respuesta.

## Dato no cerrado todavía

El literal exacto permitido por base de datos para `PreguntaReglas.TipoVinculo` no está documentado en este repositorio.

Por tanto:

- Si el usuario no lo proporciona y no aparece definido en el repo, preguntar antes de emitir SQL final ejecutable.
- Si se trabaja solo en borrador editorial, se pueden dejar placeholders temporales, pero no en la entrega final que deba ejecutarse.

## Criterios de redacción

- Redactar en español claro y preciso.
- Evitar preguntas que dependan de interpretación subjetiva.
- Los distractores deben representar errores reales de comprensión.
- La explicación de la pregunta debe resolver el concepto, no repetir solo la respuesta correcta.
- La dificultad debe guardar relación con la interacción real, no con lo conocida que sea la keyword.

## Convenciones recomendadas de puntuación

- `FACIL`: 1
- `MEDIA`: 2
- `DIFICIL`: 3

## Checklist final antes de entregar un pool

- Cada pregunta tiene `INSERT INTO "Preguntas"`.
- Cada pregunta tiene todas sus opciones.
- Cada pregunta tiene al menos un vínculo en `PreguntaReglas`.
- No se han inventado claves de catálogo.
- `VersionesReglamento.Codigo` coincide con la edición investigada y con el código verificado de la base destino; no se hereda de un ejemplo histórico.
- El literal de `TipoVinculo` está confirmado.
- Todas las cláusulas `WHERE NOT EXISTS` usan la misma clave de deduplicación que la plantilla.

Para el lector, enlaza las imágenes de cartas de Lorcast con URL verificada de su API o del mapa `.github/planes/mapa-cartas-lorcast.json`, siguiendo `.github/instructions/lorcana-obsidian-links.instructions.md`. La verificación completa sigue usando las fichas locales de set, conservadas fuera del catálogo público. No generes wikilinks públicos a esas fichas; `consulta:` no escribe el mapa ni cachés.
