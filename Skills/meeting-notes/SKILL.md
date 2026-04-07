---
name: meeting-notes
description: "Convert a meeting transcript into an Obsidian-ready meeting note. Use when: the user pastes a transcript, meeting notes need to be created, or a conversation must be turned into decisions, actions and next steps linked to a project."
---

# Meeting Notes

Convierte una transcripcion en una nota de reunion usando el template del workspace.

## Entrada

- Transcripcion o notas en bruto
- Fecha, si el usuario la da
- Proyecto, si se puede inferir o si el usuario lo indica

## Salida

- Crear una nota en `meetings/`
- Usar el template `meetings/meeting-notes-template.md`
- Completar metadata, decisiones, action items y links internos de Obsidian
- Detectar trabajo accionable nuevo y proponer alta en `tasks/backlog.md`

## Gestión de trabajo nuevo

Si de la reunión salen iniciativas, tareas o seguimientos nuevos:

1. Extrae el item accionable con el tag de proyecto correcto
2. No lo metas directamente en `active.md`
3. Propón añadirlo a `tasks/backlog.md`
4. Pregunta la prioridad (`P0`, `P1`, `P2`, `P3`) si no está clara
5. Si después sube a `P0`, entrará en `active.md` a través de `/standup`

## Salida ampliada esperada

Además de la nota, incluye un bloque breve con:

```md
## Trabajo nuevo detectado

- [Proyecto] Item detectado -> proponer alta en backlog
	- Prioridad: [PENDIENTE de confirmar o P0/P1/P2/P3]
```

## Reglas

- No inventes decisiones ni responsables
- Si falta dato clave, usa `[PENDIENTE]`
- Usa `[[Proyecto]]` cuando el proyecto sea identificable
- Prioriza decisiones, compromisos y siguientes pasos
- Todo trabajo nuevo detectado va primero a backlog
- Si la prioridad no está explícita, pregúntala
