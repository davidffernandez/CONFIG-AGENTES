# Bug Report Template

## Process

Whenever a **BUG** is requested, follow this process:

1. **Extract all relevant information** from the user's request, including screenshots or logs if provided.
2. **Ask for any missing mandatory information** before generating the ticket.
3. **Generate the bug description** using the template below.
4. **Show the draft** to the user for validation.
5. After user validation:
   - First, **create and persist the markdown `.md` file** in a single operation.
   - Second, **persist the ticket in JIRA**. Ask for validation before persisting in the `IOPPROSU` Jira project.

## Jira Fields

The BUG could include the **Jira fields:**
- **Products/Enablers - Principal**  
- **Products/Enablers - Affected**  

Ask the requester explicitly which **product enabler principal** and **product enabler affected** the change impacts.

Use the list of valid product names from the **IOP - Mappable Products** document (`docs/iop-functional-documentation/13-mappable-products.md`) to select the correct value.

## Jira Bug Description Template

```markdown
**Título**: [Concise descriptive title]

**Resumen del problema:**
[Briefly describe the core issue.]

**Pasos para reproducir:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Resultado esperado:**
[What should have happened.]

**Resultado actual:**
[What actually happened.]

**Información adicional:**
* **Referencia:** [e.g., 74-47XGP]
* **Descripción:** [e.g., GORRA COLOR BLOCK SNOOPY 1T]
* **Entorno:** [e.g., Produccion]
* [Any other relevant data]
```

## Additional Rules

- Bug descriptions are typically written in **Spanish** (unless explicitly requested otherwise).
- Always include **steps to reproduce** - they must be clear and actionable.
- Clearly differentiate **expected vs actual result**.
- Include **environment information** (Production, Staging, Development).
- Reference specific **product codes, IDs, or identifiers** when applicable.
- If screenshots or logs are available, mention them in "Información adicional".
- Always create bugs in the **IOPPROSU** project by default.

## Example Bug Report

### Example: Missing Product in Dashboard

```markdown
**Título**: Artículo 74-47XGP no aparece en dashboard de Calidad

**Resumen del problema:**
El artículo con referencia `74-47XGP` ("GORRA COLOR BLOCK SNOOPY 1T") no aparece en el dashboard de Calidad, a pesar de estar marcado como un desarrollo compartido con dicho equipo (CC).

**Pasos para reproducir:**
1. Acceder al dashboard de Calidad.
2. Buscar o filtrar por la referencia `74-47XGP`.

**Resultado esperado:**
El artículo `74-47XGP` debería ser visible en el listado, ya que el equipo de Calidad (CC) es uno de los responsables.

**Resultado actual:**
El artículo no se encuentra en el dashboard.

**Información adicional del artículo:**
* **Referencia:** `74-47XGP`
* **Descripción:** `GORRA COLOR BLOCK SNOOPY 1T`
* **Color:** `330 MULTICOLO`
* **Equipos responsables:** MD, C, **CC**
* **Entorno:** Producción
```

### Example: Form Validation Error

```markdown
**Título**: Error de validación al guardar artículo sin fecha de entrega

**Resumen del problema:**
Al intentar guardar un artículo sin rellenar el campo "Fecha de entrega esperada", el sistema muestra un mensaje de error genérico en lugar de indicar el campo específico que falta.

**Pasos para reproducir:**
1. Navegar a "Crear nuevo artículo"
2. Completar todos los campos obligatorios excepto "Fecha de entrega esperada"
3. Hacer clic en "Guardar"

**Resultado esperado:**
El sistema debería mostrar un mensaje específico: "El campo 'Fecha de entrega esperada' es obligatorio" y resaltar el campo en rojo.

**Resultado actual:**
Se muestra un mensaje genérico: "Error al guardar. Revise los datos" sin indicar qué campo falta.

**Información adicional:**
* **Entorno:** Producción
* **Navegador:** Chrome 120, Firefox 121 (reproducible en ambos)
* **Usuario afectado:** Todos los buyers
* **Frecuencia:** 100% reproducible
* **Impacto:** Alto - bloquea la creación de artículos para usuarios que no conocen todos los campos obligatorios
```

## Common Bug Categories

### Data Display Issues
- Missing data in dashboards/reports
- Incorrect calculations or aggregations
- Data not updating in real-time

### Form/Input Issues  
- Validation errors
- Data not saving
- Field constraints not enforced

### Performance Issues
- Slow page loads
- Timeouts
- Memory leaks

### Integration Issues
- API failures
- Third-party service errors
- Data sync problems

### UI/UX Issues
- Broken layouts
- Incorrect responsive behavior
- Accessibility problems

## Checklist Before Submission

✅ Title is concise and descriptive
✅ Problem summary clearly states the issue
✅ Steps to reproduce are clear and numbered
✅ Expected result is specified
✅ Actual result describes what happened
✅ Environment is specified (Production/Staging/Dev)
✅ Product/enabler fields are identified
✅ Additional context (reference IDs, user roles, etc.) included
✅ Screenshots/logs referenced if available

## Common Pitfalls to Avoid

❌ **Vague title**: "Something is broken"
✅ **Specific title**: "Product 74-47XGP missing from Quality dashboard"

❌ **No steps to reproduce**: "The feature doesn't work"
✅ **Clear steps**: "1. Navigate to dashboard 2. Search for X 3. Click save"

❌ **Missing expected result**: Only describing what went wrong
✅ **Both results**: "Expected: X should appear. Actual: X is missing."

❌ **Generic environment**: "In the app"
✅ **Specific environment**: "Production environment, Chrome browser, logged in as Buyer role"

❌ **No context**: Just the error message
✅ **Full context**: Product IDs, user roles, teams responsible, frequency, impact
