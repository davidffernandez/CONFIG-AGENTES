# ia-os — Agent Operating System para Product Owners

Un sistema de plantillas para montar tu propio **sistema operativo con agentes de IA** que te ayuden en el día a día como Product Owner o Product Manager.

La idea es simple: en lugar de empezar cada conversación con el agente desde cero, este repositorio define la memoria, los flujos y los comportamientos que el agente debe tener — convirtiendo GitHub Copilot (u otro agente) en un colaborador que conoce tus proyectos, sabe qué priorizar y sabe cómo ayudarte a ejecutar.

---

## Objetivos y utilidad

- **Eliminar el setup repetitivo.** El agente sabe quién eres, qué stack usas, cómo trabajas y qué proyectos llevas — sin tener que explicarlo en cada sesión.
- **Gestión de trabajo integrada.** Backlog, sprint activo, fases de ejecución y trazabilidad documental en texto plano, sin herramientas extra.
- **Flujo de trabajo estandarizado.** Skills invocables para cada fase: explorar, planificar, ejecutar, revisar, actualizar docs, hacer standup.
- **Portable y personalizable.** Funciona con cualquier agente compatible con instrucciones de sistema (Copilot, Cursor, Claude, etc.). Todo son ficheros de texto.

---

## Estructura del repositorio

```plaintext
ia-os/
├── BLANK-OS/          ← Plantilla base limpia para copiar y personalizar
│   ├── AGENTS.md      ← Define el rol, comportamiento y stack del agente
│   ├── MCPs/
│   │   └── config.json    ← Configuración de herramientas MCP (Jira, Confluence, etc.)
│   ├── Tasks/
│   │   ├── Backlog.md     ← Fuente de prioridad (P0–P3). Todo item nuevo entra aquí
│   │   └── Active.md      ← Sprint activo, gestionado en fases
│   ├── Projects/
│   │   └── Example Project/   ← Carpeta de proyecto con README (estado + PRD)
│   ├── Meetings/          ← Notas de reuniones generadas con /meeting-notes
│   └── Skills/            ← Skills invocables que definen el comportamiento del agente
│       ├── standup/       ← Briefing diario + movimiento backlog → active
│       ├── explore/       ← Fase de exploración y clarificación
│       ├── create-plan/   ← Generación de plan de implementación
│       ├── execute-plan/  ← Ejecución guiada del plan
│       ├── review/        ← Revisión de calidad técnica o de producto
│       ├── update-docs/   ← Sincronización de documentación
│       ├── draft-prd/     ← Redacción de PRDs
│       ├── create-issue/  ← Creación de tickets en Jira
│       ├── meeting-notes/ ← Toma de notas estructurada de reuniones
│       └── research/      ← Investigación y análisis de contexto
└── EXAMPLE-OS/        ← (próximamente) Ejemplo completo con un proyecto real
```

---

## Conceptos clave

### AGENTS.md
El fichero más importante. Define **quién es el agente**: su rol, responsabilidades, stack tecnológico, cómo debe responder y el flujo de trabajo del equipo. Es el punto de entrada que el agente lee para calibrar su comportamiento en este workspace.

### Skills
Flujos de trabajo encapsulados que el agente invoca bajo demanda. Cada skill tiene un `SKILL.md` con objetivo, fuentes de contexto, reglas y output esperado. Se invocan con `/nombre-de-skill` en el chat.

| Skill | Cuándo usarla |
|---|---|
| `/standup` | Inicio de jornada — revisa prioridades y propone foco del día |
| `/explore` | Antes de planificar — para entender bien un problema |
| `/create-plan` | Cuando el problema está claro y hay que estructurar el trabajo |
| `/execute-plan` | Con plan aprobado, para ejecutar paso a paso |
| `/review` | Para revisar calidad técnica o de producto antes de cerrar |
| `/update-docs` | Tras cambios, para mantener READMEs y trazabilidad al día |
| `/draft-prd` | Para redactar o actualizar un PRD de proyecto |
| `/create-issue` | Para crear tickets en Jira desde el contexto actual |
| `/meeting-notes` | Durante o después de una reunión |
| `/research` | Para investigar un problema o tecnología |

### Tasks (Backlog + Active)
Sistema de gestión de trabajo en texto plano:
- **`Backlog.md`** — fuente de prioridad. Usa etiquetas `P0` (este sprint), `P1` (este mes), `P2` (este quarter), `P3` (algún día). Todo item nuevo entra aquí.
- **`Active.md`** — sprint activo, gestionado en fases: `En cartera` → `Refinamiento` → `Ready to Start` → `En Curso` → `Cerrados`.

`/standup` es el puente que mueve items `P0` de backlog a active automáticamente.

### Projects
Una carpeta por proyecto con un `README.md` que actúa como fuente de verdad: estado operativo, hitos, stakeholders, PRD y tabla de trazabilidad de tareas. Se mantiene actualizado vía `/update-docs`.

### MCPs
Conexiones a herramientas externas (Jira, Confluence, Obsidian, Notion, Google Calendar) que el agente puede usar directamente. Se configuran en `MCPs/config.json`.

---

## Cómo empezar

### 1. Copia BLANK-OS
```
cp -r BLANK-OS/ mi-os/
```

### 2. Configura AGENTS.md
Abre `mi-os/AGENTS.md` y rellena:
- El nombre del proyecto o equipo
- El stack tecnológico real
- Las herramientas que usas en Product ops

### 3. Conecta tus MCPs
Edita `mi-os/MCPs/config.json` y reemplaza los `<TU_TOKEN>` con tus credenciales de Jira, Confluence u otras herramientas.

### 4. Carga tu backlog inicial
Añade tus iniciativas en `mi-os/Tasks/Backlog.md` con su prioridad (`P0`, `P1`, `P2`, `P3`) y el tag de proyecto (`[NombreProyecto]`).

### 5. Crea tu primer proyecto
Duplica la carpeta `Projects/Example Project/` y rellena el `README.md` con el estado actual del proyecto.

### 6. Lanza tu primer standup
Abre el chat del agente apuntando a tu carpeta `mi-os/` y escribe:
```
/standup
```
El agente revisará el backlog, el sprint activo y te propondrá el foco del día.

---

## Flujo de trabajo habitual

```
/standup          → Revisa qué hay en P0, propone foco del día
/explore          → Entiende el problema antes de planificar
/create-plan      → Genera plan estructurado para ejecutar
/execute-plan     → Ejecuta el plan paso a paso
/review           → Revisa calidad antes de cerrar
/update-docs      → Actualiza READMEs y trazabilidad
```

---

## Compatibilidad

Funciona con cualquier agente que soporte ficheros de instrucciones de sistema en el workspace:
- **GitHub Copilot** (VS Code) — via `AGENTS.md` / `copilot-instructions.md`
- **Cursor** — via `.cursorrules` o `AGENTS.md`
- **Claude** (Anthropic) — via `AGENTS.md`
- **Opencode** — usa directamente `MCPs/config.json`
