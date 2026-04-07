# Project README Template

Esta referencia adapta el modelo real de `projects/Modulo-alegaciones-social/README.md` al nuevo sistema de trabajo de `po-os`.

## Reglas de uso

- Destino obligatorio: `projects/[proyecto]/README.md`
- El README es fuente de verdad del proyecto (estado operativo + PRD)
- Si falta información, usar `[PENDIENTE]`
- Mantener trazabilidad con `tasks/roadmap.md`, `tasks/active.md` y `meetings/`

## Plantilla

```md
# Project: [Nombre del proyecto]

_Status: [Not started | In progress | Blocked | Done]_
_PM: [Owner] | Started: [YYYY-MM-DD] | Target: [YYYY-MM-DD o TBD]_
_Épica Jira: [KEY](https://jira.inditex.com/jira/browse/KEY) o [PENDIENTE]_

---

## What & Why

[Problema de negocio, alcance del MVP y por qué ahora]

**Linked OKR:** [PENDIENTE o referencia]

---

## Milestones

| Milestone | Target Date | Status |
|-----------|-------------|--------|
| [hito] | [fecha] | [estado] |

---

## Stakeholders

| Persona | Rol en este proyecto | Qué necesita |
|---------|----------------------|--------------|
| [nombre] | [rol] | [necesidad] |

---

## Status & Next Steps

_Last updated: [YYYY-MM-DD]_

**Status:** [estado actual]
**What happened this week:** [resumen breve]
**Blockers:** [None o detalle]
**Next step:** [siguiente paso + owner]

---

## Task Traceability (Roadmap/Active)

| Date | Source | Item | Project Tag | Priority | Active Phase | Next Skill | Doc Sync |
|------|--------|------|-------------|----------|--------------|------------|----------|
| [YYYY-MM-DD] | [roadmap/active] | [item] | [[Proyecto]] | [P0..P3] | [En cartera/Refinamiento/Ready to Start/Cerrados] | [/explore /create-plan /execute-plan /review /update-docs] | [Pendiente/Hecho] |

> Esta tabla registra el flujo real de tareas entre backlog (`roadmap`) y ejecución (`active`) y asegura su reflejo en documentación.

---

# PRD

_Status: [Draft | In Progress | Approved]_
_Last updated: [YYYY-MM-DD]_

## Problem Statement

## Solution Overview

**Descripción general:**
[Qué es la solución, a alto nivel]

**Enfoque MVP / Solución táctica:**
- [punto clave 1]
- [punto clave 2]
- [punto clave 3]

**Stack técnico:**
- **Frontend:** [tecnología/herramienta]
- **Backend:** [tecnología/herramienta]
- **Datos:** [DB/infraestructura]
- **Prototipo/Diseño:** [enlace o [PENDIENTE]]
- **Documentación técnica:** [enlace o [PENDIENTE]]

**Alternativas consideradas:**
- [Alternativa 1] (descartado — [motivo])
- [Alternativa 2] (descartado — [motivo])

---

## Usuarios / Scope

| Área | Rol | Acceso |
|------|-----|--------|
| [área] | [rol] | [acceso] |

---

## Flujo principal

1. [paso]
2. [paso]
3. [paso]

## User Stories / Tickets (si aplica)

| Key | Summary | Assignee | Status |
|-----|---------|----------|--------|
| [SUSTACSOL-XXX] | [resumen] | [owner] | [estado] |

## Success Metrics

| Métrica | Baseline | Target | Cómo medimos |
|---------|----------|--------|--------------|
| [métrica] | [base] | [objetivo] | [medición] |

## Out of Scope

| Item | Motivo |
|------|--------|
| [fuera de alcance] | [justificación] |

## Launch Plan

- Fase 1 (MVP): [scope + criterio]
- Fase 2 (extensión): [scope]
- Fase 3 (objetivo): [scope]

## Open Questions

| Pregunta | Owner | Deadline | Status |
|----------|-------|----------|--------|
| [pregunta] | [owner] | [fecha] | [Open/Closed] |

## Decisions

| # | Decisión | Status | Contexto |
|---|----------|--------|----------|
| D1 | [decisión] | [Decidido/Pendiente] | [contexto] |

## Appendix

- [Prototipo]
- [Documentación técnica]
- [Jira]
- [Fuentes adicionales]
```

## Checklist mínimo

1. El estado del proyecto y `Next step` están actualizados
2. Hitos y tickets críticos tienen trazabilidad
3. El PRD refleja alcance actual 
4. `Solution Overview` tiene:
   - Descripción general de la solución
   - Enfoque solución (puntos clave)
   - Stack técnico (Frontend, Backend, Datos, Prototipo/Diseño, Documentación)
   - Alternativas consideradas con motivos de descarte
5. Hay `Open Questions` y `Decisions` explícitas
6. Los enlaces (stack, prototipos, docs técnica) apuntan a artefactos reales o están marcados `[PENDIENTE]`
