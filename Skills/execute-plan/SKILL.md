---
name: execute-plan
description: "Execute an approved implementation plan precisely. Use ONLY when: a task in active.md is in 'Ready to Start' status, the plan is clear and approved, and it is time to write elegant, minimal, modular code with full documentation and dynamic progress tracking."
---

# Execute Plan

Ejecuta un plan ya aprobado.

## Objetivo

- Implementar exactamente lo planificado
- Mantener trazabilidad con tareas, proyecto y ticket si existe
- Dejar el item listo para `/review`
- Preparar el siguiente movimiento del item en `tasks/active.md`

## ⚠️ Cuándo invocar esta skill

**RESTRICCIÓN CRÍTICA**: Esta skill SOLO se invoca cuando:

1. ✅ El item está en `tasks/active.md`
2. ✅ Estado actual es **"Ready to Start"** (no En cartera, no Refinamiento)
3. ✅ Un `/create-plan` ha sido aprobado por el usuario
4. ✅ NO hay ambigüedades pendientes de la fase `/explore`
5. ✅ El usuario ha dicho "execute", "implement", "build it", o similar

**Si NO cumple TODOS estos criterios**: NO invokes esta skill. Retrocede a `/explore` o `/create-plan`.

### Checklist pre-ejecución

- ⬜ ¿Existe un plan aprobado?
- ⬜ ¿Todas las preguntas de exploración han sido respondidas?
- ⬜ ¿El item está en Ready to Start en active.md?
- ⬜ ¿El usuario explícitamente pidió ejecutar?

Si NO todos son ✅, PAUSA y comunica qué falta.

## Estándares de Implementación

### Código
- ✅ **Elegancia**: Código limpio, legible, sin redundancia innecesaria
- ✅ **Minimalismo**: La solución más simple que resuelve el problema exacto
- ✅ **Modularidad**: Funciones/componentes pequeños, reutilizables, bien separados
- ✅ **Patrones**: Adhiere EXACTAMENTE a los patrones existentes en la codebase
- ✅ **Documentación**: Comentarios claros en el código explicando el "por qué" (no el "qué")

### Proceso
- ✅ **Precisión**: Implementa EXACTAMENTE lo que el plan dice (no adicionales "por si acaso")
- ✅ **Bloques claros**: Si encuentras un bloqueo, DETENTE inmediatamente y explica
- ✅ **Cambios mínimos**: Toca SOLO lo necesario del repo
- ✅ **Trazabilidad**: Vincula cambios a tareas, proyecto, ticket
- ✅ **Validación en vivo**: Ejecuta tests/validaciones MIENTRAS avanzas (no al final)

## Elegancia vs Completitud

### El Dilema
- **Plan completo** vs **Código minimalista** — Ambos son mandatorios, no excluyentes

### Cómo balancear
1. **Implementa el PLAN COMPLETO** — Todo lo que el plan especifica
2. **Con CÓDIGO ELEGANTE** — Cada línea debe tener propósito claro
3. **Sin SCOPE CREEP** — No agregues "mejoras" no planeadas
4. **Si el plan es demasiado complejo** → Era un problema de exploración/planificación, no de ejecución

### Ejemplo
```
❌ INCORRECTO: Plan says "add auth check" → Tu implementas "rewrite entire auth system"
✅ CORRECTO: Plan says "add auth check" → Tu implementas SOLO el check, elegantemente
```

## Tracking Dinámico (En Vivo)

### Cómo actualizar el documento mientras ejecutas

Mientras implementas cada paso del plan:

1. **Antes de cada archivo**:
   ```
   ### Archivo: src/utils.ts
   ⏳ En progreso... (0% completado)
   ```

2. **Después de editar**:
   ```
   ### Archivo: src/utils.ts
   ✅ Completado (20% del plan terminado)
   - Función A: agregada con docs
   - Función B: refactorizada
   ```

3. **Si hay error/bloqueo**:
   ```
   ### Archivo: src/database.ts
   ❌ BLOQUEADO (20% del plan completado)
   - Razón: No puedo conectar a la DB test
   - Impacto: 3 pasos posteriores dependen de esto
   - Propuesta: Necesito credenciales de test o mock
   ```

4. **Actualización de progreso general**:
   ```
   🔄 Progreso: 45% (9/20 pasos completados)
   - ✅ Paso 1-3: Estructura base
   - ✅ Paso 4-6: Autenticación
   - ⏳ Paso 7-10: Validación (EN VIVO)
   - ⬜ Paso 11-20: API y tests
   ```

**No esperes al final**: Actualiza el markdown MIENTRAS avanzas. Cada archivo completado = actualización.

## Reglas Fundamentales

- No cambies el alcance sin decirlo
- Si encuentras un bloqueo, detente inmediatamente y explica el impacto
- Mantén los cambios mínimos y consistentes con el repo
- Ejecuta validaciones mientras avanzas, no al final
- Al terminar, evalúa si el item debe pasar a review, volver a refinamiento o salir de active

## Salida esperada

```md
## Ejecución de Plan [NOMBRE DEL ITEM/TICKET]

**Referencia**: [task/ticket/proyecto]
**Estado inicial**: Ready to Start
**Plan**: [link al plan aprobado]

---

### 🔄 Tracking en Vivo

#### Progreso General
- 🔄 **Completado**: X/Y pasos
- 📊 **Porcentaje**: X%
- ⏱️ **Estado**: [En progreso / Completado / Bloqueado]

#### Por Archivo/Componente
```
✅ Paso 1: [Descripción corta]
  - Archivo: src/...ts
  - Cambios: [1-2 líneas de qué hizo]

🏗️ Paso 2: [Descripción corta]
  - Archivo: src/...ts
  - Cambios: [en progreso]

⏳ Paso 3: [Descripción corta]
  - Archivo: src/...ts
  - Cambios: [próximo a ejecutarse]

❌ Paso X: [Descripción]
  - Razón del bloqueo: [específica]
  - Impacto: [qué se detiene]
  - Propuesta: [qué necesita para desbloquearse]
```

---

### Cambios Aplicados

- **Archivos creados**: [lista]
- **Archivos modificados**: [lista con cambios clave]
- **Archivos deletados**: [si aplica]

---

### Documentación Agregada

- Comentarios en código: [localización y propósito]
- Docstrings/JSDoc: [si aplica]

---

### Validación Realizada

- ✅ Tests pasados: [cuáles]
- ⚠️ Tests aún pendientes: [cuáles]
- 🔍 Validaciones en vivo ejecutadas: [resultados]

---

### Riesgos Detectados (Si Existen)

- [Risk 1]: [impacto y mitigación]
- [Risk 2]: [impacto y mitigación]

**Si NO hay riesgos**: "Ninguno detectado durante ejecución."

---

### Propuesta de Movimiento en active.md

**Estado sugerido**: [Una de las opciones]

1. **→ `/review`**
   - Motivo: Trabajo completado según plan, sin bloqueos, listo para revisión
   - Recomendación: Proceder a `/review` inmediatamente

2. **↩️ Volver a `Refinamiento`**
   - Motivo: [Si aparecieron dudas, scope changes, o bloqueos relevantes]
   - Detalles: [Qué necesita refinamiento]
   - Próximo paso: Refinar y luego reintentar ejecución

3. **🏁 Mover a `Cerrados / Fuera de Active`**
   - Motivo: [Si el trabajo terminó o ya no necesita seguimiento]
   - Detalles: [Por qué no necesita review]

**El movimiento DEBE ser proposición explícita, no silencioso.**

---

### Siguiente Skill

- Si `/review` está propuesto → Lee el item en review
- Si `Refinamiento` está propuesto → Vuelve a `/explore` con nuevos datos
- Si `Cerrados` está propuesto → Confirma con usuario y archiva

---

### Resumen para Task Traceability

**Cambios ejecutados en proyecto README**:
- Actualizar: Task Traceability (Roadmap/Active) table
  - Item: [nombre]
  - Next Skill: [review / explore / archived]
  - Doc Sync: [Ejecutado por `/execute-plan`]

**Próximo movimiento**: Ejecutar `/update-docs` si hay cambios en README pendientes
```
