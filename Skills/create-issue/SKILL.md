---
name: create-issue
description: "Create or update a Jira issue for a planned item. Use when: a task is ready to persist in Jira, a plan needs execution tracking, or review/update-docs detects missing ticketing."
---

# Create Issue

Usa esta skill para persistir trabajo en Jira cuando ya está suficientemente aterrizado.

## Cuándo usarla

- Desde `/create-plan`, cuando un item ya está listo para ser ejecutado
- Desde `/review`, si detectas que falta trazabilidad
- Desde `/update-docs`, si la documentación requiere ticket asociado

## Contexto mínimo

1. Proyecto afectado
2. Objetivo del item
3. Alcance concreto
4. Riesgos o dependencias
5. Fase actual en `tasks/active.md`
6. **Componente** — obligatorio, preguntar siempre
7. **Épica relacionada** — obligatorio, preguntar siempre

## Criterios de alcance antes de crear el ticket

Antes de persistir un ticket, valida que el trabajo tiene un tamaño y una forma razonables.

### Red flags de ticket demasiado grande

Si detectas alguno de estos patrones, no crees el ticket tal cual. Primero propón dividirlo o volver a `/create-plan`:

- **"y"** conectando dos acciones de usuario diferentes
- **"o"** ofreciendo alternativas de canal, flujo o comportamiento
- **"todos" / "cada" / "cualquier"** implicando cobertura completa
- Varias salidas de valor mezcladas en el mismo objetivo
- Varias operaciones CRUD empaquetadas en un único ticket
- Varios roles distintos dentro del mismo ticket

### Heurísticas de splitting relevantes

Si el ticket es demasiado grande, usa una o dos de estas heurísticas antes de persistirlo:

1. **Happy path primero**: crea primero el caso principal y deja edge cases para después
2. **Variación de datos**: separa por tipo de dato o caso de negocio si cambia el comportamiento
3. **Rol de usuario**: separa por rol si cada rol obtiene valor distinto
4. **Operaciones**: evita juntar crear, editar, borrar y consultar en el mismo ticket
5. **Reglas de negocio**: empieza por la regla más simple y añade complejidad después
6. **Pasos de workflow**: separa pasos si cada uno puede entregar valor por sí mismo
7. **Spike primero**: si hay incertidumbre técnica o funcional que impide acotar, crea exploración antes de implementación

### Anti-patrones

No persistas tickets que sean:

- Solo una capa técnica sin valor entendible para negocio o usuario
- Una división por frontend/backend/base de datos
- Un bloque que solo aporta valor cuando se juntan obligatoriamente varios tickets inseparables
- Un ticket claramente más grande de lo que el equipo puede ejecutar con seguridad en un incremento razonable

## Reglas

- Escribe en español salvo que se pida lo contrario
- No crees un ticket si aún faltan definiciones básicas
- Enseña el borrador antes de persistir si hay ambigüedad relevante
- Usa Jira del proyecto `SUSTACSOL`
- Si el scope es demasiado grande, propón splitting explícito antes de crear el ticket
- Si falta acotación, deriva a `/create-plan` o `/explore` según el caso
- **SIEMPRE preguntar el componente antes de crear el ticket.** Puedes proponer opciones basadas en el contexto del proyecto (ej. `frontend`, `backend`, `data`, `pipeline`, `diagnostics`…), pero la confirmación es obligatoria. No asumas ni omitas.
- **SIEMPRE preguntar la épica relacionada antes de crear el ticket.** Busca épicas disponibles en Jira con `jira_search` (JQL: `project = SUSTACSOL AND issuetype = Epic AND statusCategory != Done ORDER BY updated DESC`) y propón las más relevantes por contexto, pero el usuario debe confirmar o indicar otra. No crees el ticket sin este dato.

## Salida esperada

```md
## Ticket propuesto

- Tipo:
- Summary:
- Proyecto/tag:
- Componente: [confirmado por usuario]
- Épica relacionada: [confirmada por usuario]
- Descripción:
- Criterios de aceptación:
- Dependencias:
- Red flags detectadas:
- Recomendación de splitting, si aplica:
```