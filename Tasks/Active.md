
Trabajo activo del sprint actual y cola inmediata.

- `/standup` mueve aquí desde `roadmap.md` lo que entra en sprint
- `/standup` hace pull automático de los items `P0` que aún no estén aquí
- Usa tags de proyecto entre corchetes, por ejemplo `[BATStool]`
- Mantén cada item en la fase correcta
- Los items nuevos siempre aterrizan primero en `En cartera`
- Los items completados o fuera de foco salen a `Cerrados / fuera de active`
- Cada movimiento de fase aquí debe registrarse en el `README.md` del proyecto mediante `Task Traceability (Roadmap/Active)`
- Tras cambios en active, ejecutar `/update-docs` para dejar trazabilidad documental

---

## Ready to Start

Items refinados, planificados y listos para arrancar ejecución.

- Siguiente skill principal: `/execute-plan`
- Skill auxiliar posible: `/create-issue`

## En Curso

Items con plan definido y trabajo activo en marcha.

## Refinamiento

Items en análisis y aterrizaje de plan.

- Entrada habitual desde `En cartera`
- Skill principal: `/create-plan`

## En cartera

Items ya seleccionados para foco próximo, pero aún sin exploración completa.

- Entrada desde `/standup`
- Skill principal: `/explore`

## Cerrados / fuera de active

Items ya completados, pausados o que dejan de estar en foco activo.

- Mantén trazabilidad mínima del cierre o salida
- Si reaparecen como prioridad `P0`, volverán a entrar por `/standup`

