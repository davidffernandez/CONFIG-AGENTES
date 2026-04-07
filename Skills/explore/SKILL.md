---
name: explore
description: "Exploration and clarification phase for a project, initiative or technical problem. Use when: the user wants to understand a problem first, move an item from En cartera to Refinamiento, analyze a repository, or clarify scope before planning."
---

# Explore

Usa esta skill para entender el problema antes de planificar o ejecutar.

## Objetivo

- Leer el contexto relevante del proyecto, tareas y repositorios implicados
- Identificar restricciones, dependencias, riesgos y huecos
- Preparar el item para pasar de `En cartera` a `Refinamiento`
- **Clarificar TODOS los ambigüedades antes de avanzar**
- **Asegurar que NO HAY asunciones sin validar**

## Contexto a revisar

1. `tasks/roadmap.md` y `tasks/active.md`
2. `projects/[proyecto]/README.md`
3. `projects/[proyecto]/research/research.md`
4. `projects/[proyecto]/stakeholders.md`
5. Repositorio o código afectado, si aplica
6. `meetings/` recientes, si contienen decisiones relacionadas

## Salida esperada

```md
## Entendimiento actual

## Qué sabemos

## Qué falta por aclarar

## Riesgos y dependencias

## Recomendación de siguiente paso
- Seguir a `/create-plan`
```

## ⚠️ Regla Principal: NUNCA ASUMIR

### ❌ PROHIBIDO (Asunciones)
- ❌ Asumir scope más allá de lo **explícitamente descrito**
- ❌ Inventar requisitos o constraints no mencionados
- ❌ Diseñar "por si acaso" (YAGNI - You Aren't Gonna Need It)
- ❌ Llenar gaps con lógica propia o experiencia previa
- ❌ Proceder sin clarificar ambigüedades

### ✅ OBLIGATORIO
- ✅ Preguntar TODO lo que es ambiguo
- ✅ Validar cada asunción explícitamente con el usuario
- ✅ Documentar lo que se sabe vs lo que falta
- ✅ **Esperar respuestas ANTES de avanzar a `/create-plan`**

## Otras Reglas

- No implementes durante esta fase
- No inventes contexto
- Si el item no está listo, deja claro qué falta
- Si el item sí está listo, propón moverlo a `Refinamiento`

## Ciclo de Exploración

### Fase 1: Confirmación Inicial
```
✋ ESPERA - Antes de explorar, confirma:
"Entiendo que quieres explorar [PROBLEMA/FEATURE].
¿Es correcto? ¿Hay detalles clave que debería saber?"
```

### Fase 2: Exploración Profunda
- Analizar codebase + contexto relevante
- Identificar restricciones, dependencias, patrones
- Revisar decisiones previas en meetings/

### Fase 3: Identificación de Gaps
- ¿Qué preguntas no pueden responderse con el code?
- ¿Qué ambigüedades existen?
- ¿Dónde hay riesgos técnicos o de scope?

### Fase 4: Listado Claro de Questions
- Priorizar por impacto en implementación
- Una pregunta = un problema a resolver
- Nada asumido, todo explícito

### Fase 5: Esperar Clarificaciones
- **NO avances sin respuestas**
- Usuario responde las preguntas
- Actualiza understanding con nuevos datos

### Fase 6: Validación de Completitud
- ¿TODAS las preguntas tienen respuesta?
- ¿HAY aún ambigüedades sin resolver?
- ¿El item está listo para `Refinamiento` o `/create-plan`?

→ **Si SÍ**: Propón mover a siguiente fase
→ **Si NO**: Repite Fase 4-5 con preguntas restantes

## Example Exploration Session

### User Request
```
Explore: I want to add a feature that lets users export their data.
```

### AI Response
```
I understand you want to explore adding a data export feature. Let me analyze the current system first.

[After analysis...]

## Codebase Understanding

I've examined the user data management system. Currently:
- User data is stored in PostgreSQL (users, profiles, orders tables)
- There's an existing API at /api/v1/users/{id}
- Authentication uses JWT tokens
- No current export functionality exists

## Integration Points

This feature would need to:
- Add new endpoint(s) to the API
- Query multiple related tables
- Handle file generation (format TBD)
- Manage temporary file storage
- Potentially queue large exports (async)

## Identified Constraints

- Data privacy: Can users only export their own data?
- Size limits: What's the max data volume per user?
- Performance: Should large exports be async?
- Infrastructure: Current file storage is Azure Blob

## Edge Cases to Consider

- User with no data (empty export)
- Very large datasets (thousands of orders)
- Concurrent export requests from same user
- Export request while data is being modified
- Expired or invalid export links

## Questions & Ambiguities

I need clarification on the following:

1. **Export Format**
   - Why: Determines file generation approach and dependencies
   - Options: JSON, CSV, PDF, multiple formats?

2. **Data Scope**
   - Why: Affects query complexity and data volume
   - What exactly should be exported? (Profile only? Orders? History? Everything?)

3. **Access Control**
   - Why: Security implications
   - Can users only export their own data, or do admins export all users?

4. **Delivery Method**
   - Why: Affects architecture (sync vs async, storage needs)
   - Options: Direct download? Email link? Dashboard download page?

5. **Export Frequency**
   - Why: Rate limiting and resource planning
   - Should there be limits on how often a user can export?

6. **Data Retention**
   - Why: Storage and cleanup strategy
   - How long should export files be available?

7. **GDPR Compliance**
   - Why: Legal requirements
   - Is this for GDPR data portability rights? Any specific format requirements?

## Next Steps

Once these questions are answered, I will:
- Understand the complete feature scope
- Design the architecture (sync/async, storage, etc.)
- Plan the implementation approach
- Identify required dependencies or new infrastructure

Please answer the questions above so we can continue the exploration.
```

## Scope Balance

### Reasonable Exploration
✅ Common edge cases (null values, empty data, typical errors)
✅ Integration with existing patterns
✅ Performance considerations for typical use
✅ Security basics (auth, data access)

### Overboard Exploration
❌ Every possible edge case including extremely rare scenarios
❌ Deep performance optimization before knowing it's needed
❌ Complex failover scenarios unless system is critical
❌ Hypothetical future requirements not mentioned

## Templates

### Initial Confirmation Template (FASE 1)

```markdown
✋ Para asegurar que todos entendemos lo mismo:

Entiendo que quieres explorar **[FEATURE/PROBLEM]**.

**¿Es correcto?** ¿Hay algún detalle clave que debería saber antes de empezar?

Una vez confirmado, voy a:
1. Analizar el codebase y contexto relevante
2. Identificar restricciones, dependencias y gaps
3. Listar preguntas claras que necesitan respuesta
4. Esperar tus clarificaciones ANTES de avanzar
```

### Initial Exploration Request Template

```markdown
I understand you want to explore [FEATURE/PROBLEM] before implementation.

Please provide:
1. **Problem Description**: What problem are you solving?
2. **Desired Feature**: What do you want to build?
3. **Known Constraints**: Any limitations or requirements?
4. **Expected Outcome**: What should happen when complete?

I'll analyze the codebase and ask clarifying questions until we have complete understanding.
```

### Analysis Results Template

```markdown
## Current System Analysis

[Understanding of existing code and architecture]

## Integration Strategy

[How new feature fits into existing system]

## Constraints & Requirements

- [Constraint 1]
- [Constraint 2]
- [etc.]

## Edge Cases

- [Edge case 1]
- [Edge case 2]
- [etc.]

## Clarification Needed

### Question 1: [Topic]
- **Why important**: [Context]
- **Options**: [Possible interpretations]
- **Impact**: [How this affects implementation]

### Question 2: [Topic]
...

## Status

⏳ Waiting for clarification on [N] questions before proceeding.
```

### Completion Template

```markdown
✅ **Exploration Complete**

## Summary of Understanding

**Problem**: [Clear problem statement]

**Solution**: [Clear solution approach]

**Integration**: [How it fits into existing system]

**Key Decisions**:
- [Decision 1]
- [Decision 2]
- [etc.]

**Constraints**:
- [Constraint 1]
- [Constraint 2]

**Edge Cases Covered**:
- [Case 1]
- [Case 2]

## Ready to Implement

I have complete understanding and no remaining questions.

Shall we proceed with implementation?
```

## Benefits of This Approach

1. **Prevents Rework**: Understanding before building avoids costly rewrites
2. **Surfaces Assumptions**: Makes implicit assumptions explicit
3. **Reduces Scope Creep**: Clear boundaries established upfront
4. **Better Estimates**: Full understanding enables accurate effort estimation
5. **Higher Quality**: Thoughtful design leads to better implementation
6. **Shared Understanding**: Team alignment through clarifying questions

## Common Pitfalls to Avoid

❌ **Rushing to Implementation**: Skipping exploration to "save time"
✅ **Deliberate Exploration**: Time invested in understanding saves time overall

❌ **Assuming Requirements**: "I think they mean..."
✅ **Asking Questions**: "Do you mean A or B?"

❌ **Analysis Paralysis**: Overthinking every possible scenario
✅ **Balanced Analysis**: Focus on reasonable, likely scenarios

❌ **Surface-Level Understanding**: Only reading API signatures
✅ **Deep Understanding**: Reading implementation, understanding patterns

❌ **Skipping Integration**: Treating feature as isolated
✅ **System Thinking**: Understanding how everything connects

## When Exploration is Complete

The exploration phase ends when:

1. ✅ All questions answered
2. ✅ No remaining ambiguities
3. ✅ Clear understanding of existing code
4. ✅ Integration strategy defined
5. ✅ Constraints documented
6. ✅ Edge cases identified (reasonable, not exhaustive)
7. ✅ User confirms readiness

Only then: **Proceed to `/create-plan` or implementation.**

## Completion Checklist

Before moving from Exploration → Planning/Implementation, validate:

### Understanding
- ✅ Problem statement is crystal clear (not "I think...")
- ✅ Requirements are explicit, not inferred
- ✅ Scope boundaries are defined (what's IN, what's OUT)

### Questions Resolved
- ✅ Every question from Fase 4 has a definitive answer
- ✅ No "TBD" or "maybe" answers remain
- ✅ Ambiguities have been explicitly resolved (not assumed)

### Technical Clarity
- ✅ Existing code/architecture is understood
- ✅ Integration points are identified
- ✅ Constraints are documented
- ✅ Edge cases are reasonable and identified

### Readiness
- ✅ Item can move from `En cartera` → `Refinamiento` (ready to refine)
- ✅ OR ready to proceed to `/create-plan` (planning is safe)
- ✅ User explicitly confirms "yes, I understand and clarified all questions"

**If ANY checkbox is unchecked**: Go back to Fase 4-5 (ask more questions, clarify with user).

## Exploration vs Planning vs Implementation

### 🔍 Exploration (This Skill)
- **Goal**: Understand and clarify
- **Output**: Questions answered, ambiguities resolved, clear understanding
- **No planning yet**: This is discovery, not solution design
- **No code yet**: Pure analysis

### 📋 Planning (`/create-plan` skill)
- **Goal**: Design HOW to solve it
- **Input**: Exploration complete, all questions answered
- **Output**: Structured plan with steps, estimates, approach
- **Now you CAN assume**: You have full context and can design

### 🔨 Implementation (`/execute` skill)
- **Goal**: Build it
- **Input**: Plan is approved and understood
- **Output**: Working code/feature
- **Follow the plan**: Execute as documented

## Related Skills

This skill works well before:
- Implementing new features
- Refactoring existing code
- Creating Jira tickets (use explore → then create detailed user stories)
- Architecting new systems
- Planning technical improvements

## Configuration

You can customize exploration depth by specifying:
- `explore quick` - Faster, fewer questions, focus on critical ambiguities
- `explore` - Default balanced approach
- `explore thorough` - More detailed, comprehensive edge case analysis
