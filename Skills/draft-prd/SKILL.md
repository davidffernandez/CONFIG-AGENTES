---
name: draft-prd
description: "Create or update the project README as the master doc (overview + PRD). Use when: a project has no README, a README must be refreshed, or a PRD section must be drafted directly in the project README."
---

# Draft PRD

Esta skill crea o actualiza directamente `projects/[proyecto]/README.md` como documento maestro del proyecto.

## Regla principal

- Cada proyecto debe tener siempre su `README.md`
- El README integra overview operativo + PRD
- No usar `prd.md` como destino principal
- Usar como plantilla base `.github/skills/draft-prd/references/project-readme-template.md`

## Contexto mínimo

1. `projects/[proyecto]/README.md` (si existe)
2. `projects/[proyecto]/research/research.md`
3. `projects/[proyecto]/stakeholders.md`
4. `tasks/roadmap.md` y `tasks/active.md`
5. Reuniones recientes en `meetings/`
6. Cualquier documentación adicional que el usuario aporte

## Flujo de trabajo

1. Detectar proyecto objetivo
2. Verificar existencia de `projects/[proyecto]/README.md`
3. Si no existe, crearlo desde cero
4. Si existe, actualizar solo secciones afectadas
5. Si faltan datos críticos, preguntar y continuar en iteración

## Preguntas mínimas cuando falta contexto

1. ¿Objetivo actual del proyecto?
2. ¿Estado real actual?
3. ¿Hitos o tickets clave?
4. ¿Siguiente paso más importante?
5. ¿Qué parte está validada y qué parte sigue abierta?

## Estructura base del README híbrido

Seguir la estructura de `.github/skills/draft-prd/references/project-readme-template.md`.

Si faltan datos, usar `[PENDIENTE]`.

## Reglas

- No inventes research, métricas o validaciones
- Escribe corto, específico y accionable
- Si existe `prd.md` histórico, úsalo como fuente para migrar contenido útil al README
- `Solution Overview` debe siempre incluir: descripción general, enfoque MVP, stack técnico (Front/Back/Datos/Prototipo/Docs), alternativas consideradas
- El output siempre debe terminar con README creado o actualizado

## Salida esperada

```md
## README actualizado

### Proyecto
- [proyecto]

### Secciones creadas/actualizadas
- ...

### Gaps pendientes
- ...

### Preguntas para siguiente iteración
- ...

### Siguiente acción sugerida
- `/create-plan` o `/update-docs`
```

## Definición de hecho

La skill está completa cuando:

1. Existe `projects/[proyecto]/README.md`
2. El README contiene overview + PRD integrado
3. Estado y next steps están actualizados
4. `Solution Overview` está completo con:
   - ✓ Descripción general de la solución
   - ✓ Enfoque MVP / solución táctica con puntos clave
   - ✓ Stack técnico: Frontend, Backend, Datos, Prototipo/Diseño, Documentación
   - ✓ Alternativas consideradas con argumentos de descarte
5. La sección `Task Traceability (Roadmap/Active)` existe y se puede usar para sync desde standup/update-docs
6. Los gaps quedan explicitados
