---
name: update-docs
description: "Update project documentation after planning, execution or review. Use when: the source of truth in a project folder, tasks or meetings must be updated to reflect a change or a decision."
---

# Update Docs

Actualiza la documentación mínima necesaria para que el workspace siga siendo una fuente de verdad fiable.

## Contexto a actualizar

1. `projects/[proyecto]/README.md`
2. `projects/[proyecto]/research/research.md`
3. `projects/[proyecto]/stakeholders.md`
4. `tasks/backlog.md` o `tasks/active.md`
5. `meetings/` si hubo decisión relevante

## Objetivo

- Reflejar decisiones y estado real
- Cerrar el flujo después de ejecución o review
- Mantener el proyecto indexable en Obsidian
- Sincronizar el README maestro del proyecto con lo ocurrido en el flujo

## Regla principal

`projects/[proyecto]/README.md` es la fuente de verdad híbrida (overview + PRD).

Formato de referencia obligatorio: `.github/skills/draft-prd/references/project-readme-template.md`.

Cada ejecución de `update-docs` debe revisar y actualizar ese README cuando haya cambios por:

- nueva tarea en backlog o active
- nueva reunión con decisiones
- nueva funcionalidad o cambio derivado de `explore -> create-plan -> execute-plan -> review -> update-docs`

## Flujo de actualización

1. Identificar proyecto afectado
2. Revisar cambios recientes en tareas, reuniones y ejecución
3. Actualizar `projects/[proyecto]/README.md`
4. Si aplica, actualizar también `research` y `stakeholders`
5. Dejar trazabilidad explícita de qué cambió

## Qué se actualiza en README

Según el tipo de cambio:

1. Nueva tarea
	- `Status & Next Steps`
	- `Task Traceability (Backlog/Active)`
	- `Milestones` o `Open Questions` si aplica
2. Nueva reunión
	- `Status & Next Steps`
	- `Decisions` y/o `Open Questions`
	- `Appendix` con link a la nota de meeting
3. Nueva funcionalidad o cambio implementado
	- `Solution Overview`
	- `Launch Plan`, `Out of Scope` o `Success Metrics` si cambia alcance
	- `User Stories` o referencias de ticket cuando aplique

## Reglas

- Actualiza solo lo que cambió realmente
- No generes documentación genérica
- Si falta contexto para documentar, dilo
- No dejes cambios importantes fuera del `README.md` del proyecto
- Si detectas nueva tarea no registrada, propón alta en `tasks/backlog.md` con prioridad
- Si detectas que algo subió a `P0`, recuerda entrada a active por `/standup`

## Salida esperada

```md
## Documentación actualizada

### Proyecto
- [proyecto]

### Archivos actualizados
- `projects/[proyecto]/README.md`
- [otros, si aplica]

### Cambios reflejados
- Nueva tarea:
- Nueva reunión:
- Nueva funcionalidad/cambio:

### Trazabilidad del flujo
- Explore:
- Create Plan:
- Execute Plan:
- Review:
- Update Docs:

### Próxima acción sugerida
- `/standup` o `/create-issue` o cierre
```
