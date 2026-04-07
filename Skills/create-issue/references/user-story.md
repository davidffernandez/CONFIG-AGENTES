# User Story Template

## Process

Whenever a user story is requested or produced, follow this process:

1. **Validate clarity** of: user role, need, benefit, acceptance criteria scope, observability, feature flag. If missing or ambiguous, **ask first**.
2. **Produce Jira-ready description in Spanish**. UI literals introduced by the story must be bilingual (EN + ES) in notes or dedicated subsection.
3. **Show for validation** before persisting.
4. **Persist only after explicit approval**.

## Jira User Story Description Template

```markdown
---
**[Concise descriptive title]**

**As a** [user type], **I want** [need] **so that** [benefit].

---

**Acceptance Criteria**

| Acceptance Criteria |
| -- |
| Criterion 1 (clear, testable) |
| Criterion 2 |
| Criterion 3 |

---

**Scenarios**

| Scenarios |
| -- |
| **Scenario name** |
| **Given** [initial condition], **When** [action], **Then** [expected result]. |
| **Another scenario** |
| **Given** ..., **When** ..., **Then** ... |

---

**Observability**

* What to measure? Functionally. What's needed in terms of business. No technical details. If none, state explicitly.
* If not clear / not inferable: must ask before generating.

---

**Feature Flag**

* Needed? Where applied (FE, iOS, BE)? Default state prod? What should hide/disable when off? If none, state explicitly.
* If unclear / not inferable: must ask before generating.

---

**Figma / Designs**

* [Placeholder: add design links here if available]
* Do NOT remove if empty.

---

**Additional Notes (if any)**

* Technical considerations
* Dependencies
* Impact
* UI literals (EN / ES) if introduced by this story.

---
```

## Additional Rules

- **Language**: all content (summary, description, criteria, scenarios) must be in **Spanish** by default.
- **Acceptance Criteria**: single-column table, each row one criterion.
- **Scenarios**: single-column table, title row + G/W/T row pattern per scenario.
- **Always include** Observability and Feature Flag sections (even if "No aplica").
- If user role not provided, default to **"usuario"**.
- Keep criteria **clear, testable, and specific**.
- Scenarios should follow Dado/Cuando/Entonces format (Spanish Given/When/Then).
- UI text literals introduced by the story must be provided in both **English and Spanish**.

## Examples

### Good User Story

```markdown
**Enable product filtering by sustainability score**

**As a** conscious shopper, **I want** to filter products by their sustainability rating **so that** I can make environmentally responsible purchasing decisions.

---

**Acceptance Criteria**

| Acceptance Criteria |
| -- |
| Users can see a "Sustainability" filter option in the product listing page |
| Filter displays ratings from 1-5 stars |
| Selecting a rating filters products with that rating or higher |
| Filter selection persists during navigation within the category |

---

**Scenarios**

| Scenarios |
| -- |
| **Filter by high sustainability** |
| **Given** I'm on the product listing page, **When** I select "4+ stars" sustainability filter, **Then** only products with 4 or 5 stars are displayed. |
| **Clear filter** |
| **Given** I have applied a sustainability filter, **When** I click "Clear filter", **Then** all products are displayed again. |

---

**Observability**

* Track number of times sustainability filter is used per session
* Measure conversion rate for users who apply sustainability filters
* Monitor which sustainability levels are most frequently selected

---

**Feature Flag**

* Needed: Yes
* Applied: FE (web and mobile)
* Default state: Disabled
* When off: Sustainability filter option is hidden from product listing
* Rollout: Enable by department (start with Women's fashion)

---

**Figma / Designs**

* [Figma link placeholder]

---

**Additional Notes (if any)**

* Requires sustainability scores to be present in product data (dependency: product data enrichment)
* UI literals:
  - EN: "Sustainability", "Filter by sustainability rating"
  - ES: "Sostenibilidad", "Filtrar por calificación de sostenibilidad"
```

## Common Pitfalls to Avoid

❌ **Vague acceptance criteria**: "The feature should work well"
✅ **Specific criteria**: "Filter displays results within 2 seconds for up to 10,000 products"

❌ **Missing observability**: No metrics specified
✅ **Clear metrics**: "Track filter usage rate and conversion impact"

❌ **Assuming feature flags**: Not asking about rollout strategy
✅ **Explicit flag strategy**: "Feature flag on FE, disabled by default, rollout by region"

❌ **Technical scenarios**: "Database query returns filtered results"
✅ **User-facing scenarios**: "Given I select a filter, When page loads, Then I see filtered products"
