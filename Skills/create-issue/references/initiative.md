# Initiative Template

## Context

Initiatives are generated only in **Spanish** unless you explicitly ask for another language. This English file serves as a reference.

## Workflow

1. **Draft the description** and show it for validation.
2. **Only after explicit validation**, persist it into a markdown file.
3. If **required information is missing** and cannot be safely inferred, **ask clarifying questions** before generating.
4. Once the description is validated, **ask if a breakdown is needed**.
5. If accepted:
   - First propose a **hierarchical outline**: Initiative → Epics (each Epic with a short description).
   - After that, ask if you want a **further breakdown** of those Epics into tickets: user stories, technical improvements, spikes, design, etc.
6. Generating epics and stories follows the respective instructions for those artifact types.

## Jira Initiative Description Template

```markdown
---
**OBJETIVO**  
What is the goal? What problem does it aim to solve? What is expected to be achieved with this initiative? What is the business objective?

---

**ESPECIFICACIÓN FUNCIONAL Y TÉCNICA**
(Functional and technical content here)

---

**REQUISITOS**

| Criterios de Aceptación | Completado S/N |
|---|---|
|  |  |

---

**DOR - Datos obligatorios para validación de la prioridad en Jira Product Discovery (JPD)**

*Sin la siguiente información la idea no será priorizada en el panel de PAMP de JPD* 

| Criterios DoR | S/N |
|---|---|
| Especificación validada |  |
| OK SA Team |  |
| Verticales y productos afectados han sido identificados y validados (OK_Dependencias) |  |
| Coste calculado en función de las dependencias con los productos afectados |  |

---

**DOD - Comprobaciones necesarias antes de cerrar la iniciativa**

| Criterios DoD | Completado S/N |
|---|---|
| Épicas cerradas y desplegadas en producción |  |
| Se cumplen los criterios de aceptación/requisitos (si es necesario agendar sesión entre implicados si es necesario para ejecutar pruebas/flujos E2E) |  |
| Validación de UX realizada (si aplica) |  |
| Compartir funcionalidad y documentación con soporte (actualizar casos de pruebas de smoke y criterios de criticidad/prioridad para incidencias) |  |
| Compartir funcionalidad con usuarios |  |
| Métricas implementadas para monitorizar puesta en PRO que cubran todos los KPIs especificados en la iniciativa |  |

---
```

## Additional Rules

- **Always keep all template sections** even if empty (placeholders may later be filled manually).
- **Ask before assuming** details about metrics, dependencies, or scope boundaries if not stated.
- **DOR and DOD tables must always be included as-is**. Never remove them. No need to fill them, just keep as placeholders.
- Initiatives are high-level and strategic; focus on **business objectives and outcomes**.
- After validation, **offer to propose a breakdown** into epics and user stories.

## Example Initiative

```markdown
---
**OBJETIVO**  

Reducir el tiempo de lanzamiento de nuevas colecciones en ZARA KIDS - Baby de 6 semanas a 3 semanas, mediante la digitalización del proceso de validación de muestras y la automatización de la generación de fichas técnicas.

El objetivo de negocio es aumentar la capacidad de respuesta ante tendencias del mercado y reducir el time-to-market en un 50%, lo que permitirá capturar oportunidades de venta con mayor rapidez.

---

**ESPECIFICACIÓN FUNCIONAL Y TÉCNICA**

La iniciativa comprende:

1. **Digitalización de validación de muestras:**
   - Los buyers podrán subir fotos de muestras físicas
   - Sistema de comentarios y aprobaciones digitales
   - Workflow de aprobación multi-nivel (Buyer → Responsable → Dirección)
   - Integración con proveedores para envío de muestras digitales

2. **Automatización de fichas técnicas:**
   - Generación automática de fichas técnicas a partir de datos de producto
   - Plantillas configurables por tipo de artículo
   - Exportación a múltiples formatos (PDF, Excel)
   - Integración con sistema de gestión de proveedores

3. **Dashboard de seguimiento:**
   - Visibilidad en tiempo real del estado de validación de muestras
   - KPIs de tiempo de validación por colección
   - Alertas de bloqueos o retrasos

**Arquitectura técnica:**
- Frontend: React app integrada en portal existente
- Backend: Microservicio en Java Spring Boot
- Storage: Azure Blob Storage para imágenes
- Integración: APIs REST con sistemas legacy (PLM, ERP)

**Impacto estimado:**
- 200+ buyers de ZARA KIDS - Baby
- 4000+ artículos por temporada
- Reducción estimada: 3 semanas por colección
- ROI esperado: 18 meses

---

**REQUISITOS**

| Criterios de Aceptación | Completado S/N |
|---|---|
| Los buyers pueden subir y validar muestras digitalmente |  |
| El workflow de aprobación multi-nivel funciona correctamente |  |
| Las fichas técnicas se generan automáticamente con datos correctos |  |
| La integración con proveedores permite recibir muestras digitales |  |
| El dashboard muestra KPIs en tiempo real |  |
| El sistema soporta 200+ usuarios concurrentes |  |
| Tiempo de respuesta < 2 segundos para operaciones críticas |  |

---

**DOR - Datos obligatorios para validación de la prioridad en Jira Product Discovery (JPD)**

*Sin la siguiente información la idea no será priorizada en el panel de PAMP de JPD* 

| Criterios DoR | S/N |
|---|---|
| Especificación validada | Sí |
| OK SA Team | Sí |
| Verticales y productos afectados han sido identificados y validados (OK_Dependencias) | Sí - Desarrollo de Producto, Dirección y Planificación |
| Coste calculado en función de las dependencias con los productos afectados | Sí - 240 días/persona estimados |

---

**DOD - Comprobaciones necesarias antes de cerrar la iniciativa**

| Criterios DoD | Completado S/N |
|---|---|
| Épicas cerradas y desplegadas en producción |  |
| Se cumplen los criterios de aceptación/requisitos (si es necesario agendar sesión entre implicados si es necesario para ejecutar pruebas/flujos E2E) |  |
| Validación de UX realizada (si aplica) |  |
| Compartir funcionalidad y documentación con soporte (actualizar casos de pruebas de smoke y criterios de criticidad/prioridad para incidencias) |  |
| Compartir funcionalidad con usuarios |  |
| Métricas implementadas para monitorizar puesta en PRO que cubran todos los KPIs especificados en la iniciativa |  |

---
```

## Breakdown Strategy

After the initiative is validated, offer to create a breakdown:

### Level 1: Initiative → Epics

```
Initiative: Reducir tiempo de lanzamiento de colecciones ZARA KIDS - Baby

├── Epic 1: Digitalización del proceso de validación de muestras
│   Objetivo: Permitir a buyers validar muestras digitalmente con workflow de aprobación
│
├── Epic 2: Automatización de generación de fichas técnicas
│   Objetivo: Generar automáticamente fichas técnicas a partir de datos de producto
│
├── Epic 3: Dashboard de seguimiento y KPIs
│   Objetivo: Visibilidad en tiempo real del estado de validaciones y métricas
│
└── Epic 4: Integración con sistemas de proveedores
    Objetivo: Conectar con proveedores para recepción de muestras digitales
```

### Level 2: Epics → User Stories / Tech Improvements / Spikes

For each epic, break down into:

**Epic 1: Digitalización del proceso de validación de muestras**

**User Stories:**
- Como buyer, quiero subir fotos de muestras para validarlas digitalmente
- Como buyer, quiero añadir comentarios a las muestras para comunicar cambios
- Como responsable, quiero aprobar o rechazar muestras digitalmente
- Como buyer, quiero recibir notificaciones cuando una muestra es aprobada/rechazada

**Technical Improvements:**
- Implementar servicio de almacenamiento de imágenes en Azure Blob Storage
- Crear API REST para gestión de muestras digitales
- Implementar sistema de notificaciones en tiempo real (WebSockets)

**Spikes:**
- ZARA KIDS - Baby — Investigar calidad mínima de imagen requerida para validación
- ZARA KIDS - Baby — Definir estructura de comentarios y workflow de aprobación

**Design:**
- Diseñar interfaz de subida de muestras
- Diseñar vista de aprobación para responsables
- Diseñar sistema de comentarios y anotaciones sobre imágenes

## Common Pitfalls to Avoid

❌ **Vague objective**: "Mejorar el proceso de compras"
✅ **Clear objective**: "Reducir tiempo de lanzamiento de colecciones de 6 a 3 semanas mediante digitalización"

❌ **Missing business context**: Only technical description
✅ **Business focus**: Clear business objective, ROI, impact on users/processes

❌ **No scope boundaries**: Everything related to the domain
✅ **Clear scope**: Specific systems, user groups, and explicit exclusions

❌ **Removing DOR/DOD tables**: They look empty so delete them
✅ **Keep all tables**: Always keep DOR and DOD tables as placeholders

❌ **No breakdown offered**: Just creating the initiative
✅ **Proactive breakdown**: Offer to break down into epics and stories after validation

❌ **Technical-first**: Starting with architecture
✅ **Business-first**: Start with business objective, then technical specification

## Checklist Before Submission

✅ Clear business objective stated
✅ Functional and technical specification included
✅ Success criteria defined in table format
✅ DOR table included (even if empty)
✅ DOD table included (even if empty)
✅ Impact and ROI mentioned (if known)
✅ Dependencies identified
✅ Scope boundaries clear
✅ Written in Spanish (unless requested otherwise)
✅ Breakdown offered after validation

## Jira Fields for Initiatives

When creating in Jira, remember:
- **Vertical Owner** (`customfield_42960`): Required - must be one of the valid verticals
- **Portfolio Priority** (`customfield_45761`): Required - default to "No Priority"
- **Labels**: Always include `AI_CREATED`

Valid verticals:
- Desarrollo de Producto
- Dirección y Planificación
- Ingeniería
- Materias Primas
- Producto Terminado
- Proveedor
- Sostenibilidad Corporativa
- Engineering Management
- Procesos
- Tech Contributors
