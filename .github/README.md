# Customizaciones del workspace

[AGENTS.md](../AGENTS.md) es la entrada principal. El agente selecciona modo y
skills y conserva la responsabilidad de validar y completar la petición.

- `copilot-instructions.md`: adaptador a AGENTS, sin segundo contrato.
- `skills/`: ocho implementaciones mantenidas; sus entradas `.agents/skills/`
  son adaptadores de descubrimiento para Codex, no copias de procedimientos.
- `instructions/`: convenciones por tarea o patrón; timing/robos orientan qué
  verificar con evidencia vigente, sin constituir una autoridad normativa.
- `agents/lorcana-ruling.agent.md`: compatibilidad hacia el modo/workflow principal;
  no aporta una evaluación independiente.
- `prompts/`: archivo de prompts retirados, no activación operativa.
- `planes/`: registros y planes fechados; no políticas actuales por su mera presencia.

La transacción editorial obligatoria vive solo en
[lorcana-ruling-workflow](skills/lorcana-ruling-workflow/SKILL.md). La investigación
normativa y recuperación se mantienen en `query-lorcana` del motor mediante
[la integración](lorcana-rules-engine.md). Los datos privados permanecen fuera de
la bóveda, con sus contratos y rutas existentes.

Véase [la arquitectura vigente](../Arquitectura%20de%20Skills%20-%20Agente%20Lorcana.md)
para catálogo, modos, independencia y límites. Las premisas históricas no gobiernan
el trabajo. No es necesario cargar este índice completo en cada consulta.
