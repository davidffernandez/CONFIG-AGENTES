# Spike Template (ZARA KIDS - Baby)

## Context

These SPIKES are specifically for **ZARA KIDS - Baby** department and represent **small functional improvements or quick deliverables**, not research tasks.

Each SPIKE must describe a **user-facing enhancement** or **minor adjustment** to an existing process. The goal is to deliver a concise, testable change with clear expected results.

## Process

1. **Confirm the user request and area** (module/team) are clear. If any information is missing, ask before generating.
2. These SPIKES represent **small functional improvements**, not research tasks. Each must describe a **user-facing enhancement**.
3. The goal is to deliver a **concise, testable change** with clear expected results.
4. **Present the full issue description** for validation (nothing is persisted yet).
5. After user validation:
   - First, **create and persist the markdown `.md` file** in a single operation.
   - Second, **persist the ticket in JIRA**. Ask for validation before persisting in the `IOPPROSU` Jira project.
6. Always output the SPIKE in **Jira-ready Spanish**, following the format below.

## Jira Fields

The SPIKE must always include the **Jira field:**
- **Products/Enablers - Affected**

Ask the requester explicitly which **product or enabler** the change impacts.

Use the list of valid product names from the **IOP - Mappable Products** document (`docs/iop-functional-documentation/13-mappable-products.md`) to select the correct value.

## Jira Spike Description Template

```markdown
---
**ZARA KIDS - Baby — [Concise descriptive title]**

**User / Department**  
Identify who requested the change and from which area (e.g., "Buyer KIDS - Baby / Department: Purchases").

---

**Objective**  
Describe clearly the improvement or functionality requested.  
Example: "Allow buyers to use cost as an editable parameter when calculating markups."

---

**Detected Issue / Current Limitation**  
Briefly explain the problem the user faces today and why this change is needed.  
Example: "Currently, the markup simulator only calculates based on the sale price and doesn't allow modifying the cost field, limiting the buyer's ability to test scenarios."

---
```

## Additional Rules

- Keep the **objective** and **deliverables** short, factual, and outcome-oriented.
- Do **not** include implementation details or acceptance tests.
- Always create the spike in the **JIRA project IOPPROSU**.
- All titles must start with **ZARA KIDS - Baby — [Short title]**.
- Keep descriptions **concise and functional**, focusing on what users need to do, not how to implement it.
- Avoid technical detail — these SPIKES are **delivery-oriented** user requests.
- Each SPIKE should describe a change that can be implemented, tested, and released independently.
- Use `IOP-product-functional-overview.md` to understand product scopes if needed.
- By default, all Spikes must be assigned to the user **ANGELGAL**.
- Return to the user always the link to the jira ticket created.

## Example Spike

### Example: Editable Cost in Markup Calculator

```markdown
---
**ZARA KIDS - Baby — Coste editable en simulador de márgenes**

**User / Department**  
Buyer KIDS - Baby / Departamento: Compras

---

**Objective**  
Permitir que los buyers puedan utilizar el coste como parámetro editable al calcular los márgenes, facilitando la simulación de diferentes escenarios de pricing.

---

**Detected Issue / Current Limitation**  
Actualmente, el simulador de márgenes solo calcula en base al precio de venta y no permite modificar el campo de coste, lo que limita la capacidad del buyer de probar diferentes escenarios antes de tomar decisiones de pricing.

---
```

### Example: Add Filter by Collection

```markdown
---
**ZARA KIDS - Baby — Añadir filtro por colección en buscador de artículos**

**User / Department**  
Buyer KIDS - Baby / Departamento: Compras

---

**Objective**  
Incluir un filtro de "Colección" en el buscador de artículos para que los buyers puedan localizar rápidamente artículos específicos de una colección (e.g., SS25, FW25).

---

**Detected Issue / Current Limitation**  
Actualmente, el buscador no permite filtrar por colección, obligando a los buyers a revisar manualmente grandes listados de artículos o utilizar filtros indirectos que no siempre son precisos.

---
```

### Example: Export to Excel Functionality

```markdown
---
**ZARA KIDS - Baby — Exportar informe de stock a Excel**

**User / Department**  
Analyst KIDS - Baby / Departamento: Planificación

---

**Objective**  
Permitir la exportación a Excel del informe de stock disponible para facilitar el análisis offline y la compartición de datos con otros departamentos.

---

**Detected Issue / Current Limitation**  
Actualmente, el informe de stock solo se puede visualizar en pantalla, pero no exportar, lo que obliga a los analistas a copiar manualmente los datos o hacer capturas de pantalla.

---
```

## Spike Categories

### UI/UX Enhancements
- Adding filters or search capabilities
- Improving form usability
- Adding export/import functionality

### Parameter Adjustments
- Making fields editable that were read-only
- Adding new configurable parameters
- Changing default values

### Data Display Improvements
- Adding new columns to reports
- Showing additional information
- Improving data visualization

### Process Optimizations
- Reducing manual steps
- Adding shortcuts or quick actions
- Improving workflow efficiency

## Checklist Before Submission

✅ Title starts with "ZARA KIDS - Baby —"
✅ User/Department is identified
✅ Objective is clear and outcome-focused
✅ Current limitation explains why it's needed
✅ Description is in Spanish
✅ No technical implementation details included
✅ Product/Enabler affected is identified
✅ Assigned to ANGELGAL (default)
✅ Project is IOPPROSU

## Common Pitfalls to Avoid

❌ **Technical focus**: "Implement API endpoint for cost calculation"
✅ **User focus**: "Allow buyers to edit cost field in markup simulator"

❌ **Research spike**: "Investigate best practices for pricing algorithms"
✅ **Delivery spike**: "Add export to Excel button on stock report"

❌ **Too broad**: "Improve the entire purchase workflow"
✅ **Specific**: "Add collection filter to article search"

❌ **Missing context**: Just stating what to build
✅ **Clear context**: Explaining current limitation and why it's needed

❌ **Generic title**: "Mejorar calculadora"
✅ **Specific title**: "ZARA KIDS - Baby — Coste editable en simulador de márgenes"
