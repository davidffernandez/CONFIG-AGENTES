---
name: review
description: "Review changes after execution. Use ONLY after /execute-plan has completed and the proposed next step is /review, to detect bugs, regressions, gaps or missing follow-up actions."
---

# Review

Revisa los cambios realizados con mentalidad de calidad y riesgo.

## Objetivo

- Detectar bugs, regresiones y huecos
- Validar que el cambio responde al plan
- Proponer siguientes acciones y si hace falta `/create-issue`
- Proponer el siguiente estado del item en `tasks/active.md`

## Flujo e invocacion

Esta skill se invoca despues de `/execute-plan`.

### Criterios minimos para invocar

1. Se ejecuto `/execute-plan` para el item actual
2. Existe evidencia de cambios (codigo, docs o automatizacion)
3. La propuesta de siguiente paso de ejecucion fue `/review`

Si no se cumplen, no forzar review: volver a completar ejecucion o refinamiento.

## Prioridades

1. Comportamiento incorrecto o roto
2. Riesgo técnico o deuda introducida
3. Falta de pruebas o validación
4. Documentación desalineada

## Checklist de revision de codigo

- Logging: sin `console.log`; usa logger adecuado con contexto
- Error handling: `try-catch` en async cuando aplica, manejo centralizado, mensajes utiles
- TypeScript: sin `any`, sin `@ts-ignore`, tipos/interfaces claros
- Production readiness: sin debug statements, sin TODOs pendientes, sin secretos hardcodeados
- React/Hooks: `useEffect` con cleanup cuando corresponde, dependencias completas, evitar loops
- Performance: evitar re-renders innecesarios, memoizar calculos costosos cuando aplique
- Security: auth validada, inputs validados, RLS/politicas aplicadas cuando aplique
- Architecture: respeta patrones existentes y ubicacion correcta del codigo

## Decisión de estado tras review

Después de revisar, propone explícitamente uno de estos movimientos:

1. **Volver a `Refinamiento`**
	- Si hay findings que obligan a replantear alcance, solución o plan
2. **Seguir a `/update-docs`**
	- Si el cambio está correcto y solo falta reflejarlo en la documentación o trazabilidad
3. **Mover a `Cerrados / fuera de active`**
	- Si no hay findings relevantes y no quedan acciones abiertas

No cierres ni muevas el item sin justificar el motivo.

## Salida esperada

```md
### ✅ Looks Good
- [Item 1]
- [Item 2]

### ⚠️ Issues Found
- **[Severity]** [File:line] - [Issue description]
	- Fix: [Suggested fix]

## Riesgos residuales

## Propuesta de movimiento en active
- Estado sugerido: `Refinamiento` o `/update-docs` o `Cerrados / fuera de active`
- Motivo:

## Siguiente skill
- `/update-docs` si procede

### 📊 Summary
- Files reviewed: X
- Critical issues: X
- Warnings: X
```

## Severity Levels

- **CRITICAL**: Seguridad, perdida de datos o crashes
- **HIGH**: Bugs funcionales, performance severa o UX bloqueante
- **MEDIUM**: Calidad de codigo, mantenibilidad, deuda relevante
- **LOW**: Estilo o mejoras menores

## Reglas

- Findings primero, resumen después
- Si no hay findings, dilo explícitamente
- No maquilles riesgos
- Si hay findings importantes, no propongas cierre
- Si solo queda reflejar cambios o decisiones, deriva a `/update-docs`
