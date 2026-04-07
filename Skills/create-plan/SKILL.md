---
name: create-plan
description: "Create an execution plan for a refined item. Use when: an explored task is ready to move from Refinamiento to Ready to Start, the user asks for a plan, or a project needs phased execution."
---

# Create Plan

Convierte el análisis en un plan ejecutable y verificable.

## Contexto mínimo

1. Resultado de `/explore`
2. Proyecto afectado
3. Estado actual en `tasks/active.md`
4. Repositorio o sistema afectado
5. Riesgos, dependencias y decisiones abiertas

## Objetivo

- Preparar el item para `Ready to Start`
- Dividir el trabajo en tareas de implementación verificables
- Identificar cuándo un bloque es demasiado grande y necesita splitting
- Dejar una propuesta lista para que el usuario confirme manualmente si quiere crear tickets

## Criterios de splitting antes de planificar

Antes de cerrar el plan, valida que el alcance no esté sobredimensionado.

### Red flags

Si detectas estos patrones, no cierres un único plan monolítico:

- **"y"** uniendo dos acciones o resultados distintos
- **"o"** mezclando alternativas de canal, flujo o solución
- **"todos" / "cada" / "cualquier"** sugiriendo cobertura completa de golpe
- Múltiples roles en el mismo bloque
- Varias operaciones CRUD empaquetadas
- Varios pasos de workflow que no deberían salir juntos

### Heurísticas a aplicar

Usa una o dos de estas heurísticas para bajar el trabajo a tareas implementables:

1. **Happy path primero**
2. **Variación de datos**
3. **Rol de usuario**
4. **Operaciones**
5. **Reglas de negocio**
6. **Pasos de workflow**
7. **Spike primero** si la incertidumbre bloquea el sizing

### Anti-patrones

No conviertas el plan en:

- Un reparto por frontend/backend/base de datos
- Una lista de subtareas puramente técnicas sin valor entendible
- Un bloque tan grande que luego obligue a crear tickets imposibles de ejecutar como un incremento razonable

## Salida esperada

```md
## Plan de implementación

### Objetivo

### Alcance propuesto

### Tareas de implementación
1. [Tarea concreta]
	- Resultado esperado:
	- Dependencias:
	- Riesgos:
2. [Tarea concreta]
	- Resultado esperado:
	- Dependencias:
	- Riesgos:

### Validación de alcance
- Red flags detectadas:
- Heurísticas aplicadas:
- ¿Hace falta dividir más?: Sí/No

### Riesgos

### Validación

### Confirmación pendiente del usuario
- ¿Creamos ticket para cada tarea?: Sí/No

### Siguiente skill sugerida
- `/create-issue` si el usuario confirma ticketing
- `/execute-plan` si el trabajo ya está preparado para ejecutar
```

## Reglas

- No ejecutes todavía
- Si falta contexto crítico, no cierres el plan
- El plan debe ser corto, concreto y accionable
- El output principal debe ser una lista de tareas de implementación, no un texto genérico por fases
- No crees tickets automáticamente desde esta skill
- Si el scope sigue siendo demasiado grande, vuelve a trocearlo antes de proponer ticketing
