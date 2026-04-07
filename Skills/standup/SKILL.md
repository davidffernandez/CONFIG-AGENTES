---
name: standup
description: "Daily standup and proactive task orchestration. Use when: the user runs /standup, asks what to focus on today, wants to review sprint work, or wants to move items from backlog to active."
---

# Standup

Genera el briefing diario y actualiza el sistema de trabajo.

## Objetivo

- Revisar `tasks/backlog.md` (backlog) y `tasks/active.md`
- Detectar todo lo que esté en `P0` y no exista todavía en `tasks/active.md`
- Mover a `tasks/active.md` lo que entra en sprint
- Detectar siguientes avances recomendados entre `En cartera`, `Refinamiento` y `Ready to Start`
- Preguntar proactivamente si alguna prioridad de backlog debe subir o bajar
- Recomendar foco diario
- Dejar propuesta de trazabilidad para actualizar `projects/[proyecto]/README.md` usando la sección `Task Traceability (Backlog/Active)` del template

## Fuentes

1. `tasks/backlog.md`
2. `tasks/active.md`
3. `meetings/` recientes
4. Proyectos afectados en `projects/`
5. Jira, si hace falta validar estado real de ejecución

## Reglas

- Todo item nuevo va primero a `tasks/backlog.md` (backlog), nunca directo a `active.md`
- Si el usuario pide añadir algo nuevo, primero pregunta su prioridad (`P0`, `P1`, `P2`, `P3`)
- Todo `P0` que no esté ya en `active.md` debe proponerse y moverse a `En cartera` al ejecutar `/standup`
- Mueve a `En cartera` solo lo que realmente entra en sprint
- No inventes tareas nuevas fuera de backlog o reuniones
- Usa tags de proyecto consistentes
- Propón claramente el siguiente skill recomendado para cada item
- Si detectas nuevos `P0`, muévelos a `En cartera` en ese mismo `/standup`
- Si detectas items activos que ya no son prioritarios, pregunta si deben bajar en backlog
- Si un item ya pasó por `Ready to Start` y está completado o ya no requiere seguimiento, proponlo para `Cerrados / fuera de active`
- Cada cambio de estado/prioridad detectado en standup debe incluir propuesta de sync en `README.md` del proyecto afectado
- La propuesta de sync debe mapear: `Source (backlog/active)`, `Item`, `Priority`, `Active Phase`, `Next Skill`
- Si hubo cambios, cerrar siempre con recomendación explícita de `/update-docs`

## Lógica operativa

### Entrada automática desde backlog

1. Lee la sección `P0` de `tasks/backlog.md`
2. Compara esos items con `tasks/active.md`
3. Todo item que esté en `P0` y no aparezca en active entra en `En cartera`
4. Señala cuáles son nuevos respecto al standup anterior

### Gestión proactiva de prioridades

- Si aparece trabajo nuevo, pregunta primero la prioridad y añádelo a backlog
- En el siguiente `/standup`, revisa si hay cambios de prioridad
- Si un item sube a `P0`, lánzalo automáticamente a `active.md`

### Gestión del flujo en active

- `En cartera` -> sugerir `/explore`
- `Refinamiento` -> sugerir `/create-plan`
- `Ready to Start` -> sugerir `/execute-plan`
- `Completado` o `sin seguimiento` -> sugerir mover a `Cerrados / fuera de active`

### Bridge tasks -> README

1. Identificar proyecto por tag de cada item (`[Proyecto]`)
2. Agrupar cambios del standup por proyecto
3. Preparar delta de trazabilidad por proyecto para `README.md`:
   - source: backlog o active
   - item: bloque/tarea
   - priority: `P0..P3`
   - active phase: `En cartera | Refinamiento | Ready to Start | Cerrados`
   - next skill sugerida
4. Si el delta no está reflejado en README, recomendar `/update-docs` inmediatamente

## Salida esperada

```md
## Standup - [fecha]

### Nuevos P0 detectados en backlog

### Entra hoy en active

### Estado actual de active

### Siguiente movimiento recomendado
- [item] -> `/explore` o `/create-plan` o `/execute-plan`

### Cambios de prioridad a confirmar

### Propuesta de cierre / salida de active

### Delta para README por proyecto (Task Traceability)
- [Proyecto]: [source] | [item] | [priority] | [phase] | [next skill]

### Acción de documentación
- `/update-docs` sobre [Proyecto(s)] para reflejar delta de tasks

### Foco del día
```
