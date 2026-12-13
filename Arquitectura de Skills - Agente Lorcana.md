# Arquitectura de Skills - Agente Lorcana

Estado: diseño implementado y refinado el 13/12/2026. La entrada operativa es
[AGENTS.md](AGENTS.md); este documento explica responsabilidades y límites.

## Agente principal y capacidades

El agente principal interpreta la petición, selecciona modo y permisos, carga solo
los skills pertinentes, coordina herramientas, evalúa suficiencia de evidencia,
revisa, valida y completa los efectos autorizados antes de comunicar el resultado.
El motor independiente aporta Python, SQLite FTS5, CLI, identidad de fuentes/cartas,
fechas, hashes, citas, staging y controles deterministas. La wiki conserva artículos,
convenciones, enlaces internos, tags, índices y publicación. No se duplica su índice
ni se usa MCP, CLI histórica, servicio persistente u otro orquestador.

La investigación normativa tiene una sola implementación: `query-lorcana` del
motor y su referencia `references/research.md`. Cualquier afirmación normativa,
también en estrategia, capturas, exámenes o auditorías, exige comprobar premisas,
leer evidencia decisiva completa, buscar contraevidencia y evaluar suficiencia.
La validez de una cita no prueba que respalde la conclusión. La recuperación
técnica permanece en `docs/architecture/recuperacion.md` del motor, incluida la
lectura del documento canónico local accesible cuando falla la recuperación.

## Selección y transacción editorial

| Petición | Flujo y límites |
| --- | --- |
| `consulta:` o invocación de consulta rápida | Investigación de solo lectura; sin archivos, cachés ni reconstrucción |
| `documenta:` | Transacción editorial completa |
| Pregunta ordinaria de reglas | La misma transacción completa, salvo restricción expresa |
| `actualiza:` | Mantenimiento autorizado de fuentes/índices, sin editar artículos |
| Auditoría o impacto de reglas | Skill de validación del motor; informes allí, wiki de solo lectura |
| Lectura de captura | Extracción primero; una petición de ruling conserva el modo aplicable |
| Análisis, docencia, podcast | Artefactos privados, sin publicación de datos personales |

La única implementación del ciclo completo es
[lorcana-ruling-workflow](.github/skills/lorcana-ruling-workflow/SKILL.md).
Ordena investigación, cartas exactas/erratas, búsqueda de duplicados, destino
canónico, staging, validación y revisión semántica, exportación, incorporación,
índices/tags/enlaces, portada cuando procede, validación de la transacción,
sincronización selectiva de la instantánea editorial y SQLite del motor,
commit y push autorizados, Publish selectivo verificado y respuesta final.
No se delegan portada, índices o publicación a una selección automática opcional.
Las restricciones posteriores de Iván prevalecen sin cancelar la autorización
habitual de futuras transacciones. Si nada cambia, no hay commit vacío ni publicación
de pendientes antiguos. Se conservan cambios ajenos incluso en archivos compartidos.

La sincronización del motor forma parte del cierre autorizado, también si se
trabaja solo en local; no depende de pedir mantenimiento después. La herramienta
recibe las rutas exactas, produce un plan revisable, valida hashes/alcance,
construye un índice separado y conserva el par anterior. Excluye fuentes oficiales,
cartas y cambios ajenos. Un resultado `unchanged` verifica sin reescribir; varias
revisiones el mismo día se distinguen por versión. Si falla, quedan pendientes
esa fase y los efectos remotos. Consultas y auditorías no la ejecutan. Los recibos
y backups quedan en staging del motor, fuera de Git/Publish de la wiki y sin
alterar la prueba histórica del manifiesto con que se revisó/exportó el artículo.

## Catálogo mantenido y compatibilidad

| Skill de la wiki | Responsabilidad |
| --- | --- |
| lorcana-consulta-rapida | Modo, permisos y acceso a la investigación del motor |
| lorcana-ruling-workflow | Transacción editorial completa y cierre |
| lorcana-api-set-import | Comprobar/importar corpus comunitario de sets local |
| lorcana-sql-question-pools | Candidatas verificadas y seed SQL, sin ejecutarlo |
| lorcana-analista-jugadas | Plan previo y diagnóstico sobre una posición limitada |
| lorcana-revisora-jugadas | Plan independiente y revisión crítica con procedencia |
| profesora-lorcana | Enseñanza revisada, ejercicios y seguimiento privado |
| lorcana-guionista-podcast | Adaptación fiel de enseñanza a texto para audio |

Las implementaciones de estos ocho skills se mantienen en `.github/skills/`.
Cada entrada `.agents/skills/` es un adaptador delgado para descubrimiento Codex;
no hay una segunda copia histórica activa. Copilot admite ambas ubicaciones; el
agente sigue la referencia mantenida aunque encuentre un adaptador. No se presupone
que cualquier cliente cargue automáticamente todas las capas de `.github`.
`copilot-instructions.md` y `lorcana-ruling.agent.md` remiten a AGENTS y a sus skills.
El agente custom conserva compatibilidad, sin autoridad ni independencia adicionales.
Las instrucciones especializadas mantienen convenciones editoriales y listas de
comprobación, sin sustituir el protocolo normativo. Los patrones `applyTo` son
cadenas de globs compatibles con Copilot; los demás archivos se cargan por necesidad.

## Independencia y privacidad

Analista y revisora requieren contextos separados y planes guardados sobre la misma
posición antes de conocer elección/diagnóstico. Coordinación usa los contratos y
herramientas existentes, hashes canónicos, recibos, procedencia y cadenas de
sucesión. Un hash o helper no acredita qué leyó un modelo ni impone una barrera de
permisos. Una revisión contaminada se declara retrospectiva; nunca se certifica
ciega. Profesora enseña y guionista adapta: ninguna es otra evaluación independiente.
Una revisión editorial en el mismo contexto se identifica como tal.

Los datos privados siguen en `lorcana-trabajo` o `LORCANA_TRABAJO`, resueltos mediante
`herramientas/rutas_trabajo.py`. No se trasladan a la bóveda ni se reescriben sus
originales/hashes. Contratos y referencias privadas se cargan solo para su tarea.

## Histórico, recuperación y límites comprobables

El antiguo MCP y `herramientas/consulta_lorcana` permanecen para trazabilidad, sin
uso normal ni fallback silencioso. Premisas históricas, planes fechados, prompts
retirados y mediciones pasadas no gobiernan ejecución. La recuperación vigente
pertenece al motor; una avería Git o Publish limita esa etapa, no evidencia intacta.

La transacción es un procedimiento del agente con controles deterministas, no un
commit atómico entre sistemas ni una prueba automática del respaldo semántico.
Se informa de fallos parciales y cobertura sin examinar. Un recorrido estático de
descubrimiento no demuestra selección automática en un cliente recién abierto.
Remote requiere ambos proyectos accesibles en el host; la CLI portátil no acredita
por sí sola una sesión remota real. Las pruebas de esta tarea no publican ni hacen push.
