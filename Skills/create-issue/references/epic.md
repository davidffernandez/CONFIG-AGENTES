# Epic Template

## Process

Whenever an Epic is requested, follow this process:

1. **Ask clarifying questions** if any mandatory component (Objective, Success Criteria, Observability, Feature Flag context) is missing or ambiguous.
2. **Generate all content in Spanish** (summary, description, criteria, scenarios). UI literals introduced must be bilingual (EN + ES).
3. **Present the full Jira-ready description** for validation (nothing is persisted yet).
4. After validation, **create/persist the markdown file** (if that is part of the workflow).
5. **Ask if a proposed breakdown is needed** (Epic → User Stories / Technical Improvements / Spikes / Design).
6. If the Epic appears **too large**, proactively suggest splitting into multiple epics.
7. **Surface any overlooked aspect** (e.g., missing observability strategy, risk areas, Feature Flag rollout detail).

## Jira Epic Description Template

```markdown
---

**Objective**: 

[What is the goal? What problem does this solve? What value does it deliver?]

---

**Success Criteria**:

| Success Criteria |
| -- |
| Clear, testable criterion 1 |
| Criterion 2 |
| Criterion 3 |

---

**Scenarios**

| Scenarios |
| -- |
| **Scenario name in bold**|
| **Given** ... **When** ... **Then** ... |

---

**Figma / Designs**

* [Placeholder: add design links here if available]
* ⚠️ If no Figma links are provided, DO NOT remove this section.

---

**Scope - Includes**:

Define what is inside the scope.

---

**Scope - Excludes**:

Define what is explicitly out of scope.

---

**Observability**

* What needs to be measured?
* If nothing to measure, state that explicitly.
* If unclear / not inferable: must ask before generating.

---

**Feature Flag**

* Is a feature flag required?
* Department level configuration?
* Where does it apply? (FE, iOS, BE)
* Default production state (enabled/disabled)?
* Dependencies on other features?
* If unclear / not inferable: must ask before generating.

---

**Notes**: 

Technical considerations, dependencies, risks, sequencing.

---
```

## Additional Rules

- **Use the user story style** ("As a ... I want ... so that ...") only inside user stories derived from epics, **not in the epic itself** unless requested.
- **Acceptance criteria** appear as a single-column table.
- **Scenarios** appear in a separate single-column table; each scenario has a bold title row and a following G/W/T row.
- **Language**: all content must be in **Spanish** by default.
- **Always include** Observability and Feature Flag sections (even if "No aplica").
- **Keep Figma/Designs section** even if empty.
- Clearly separate **Scope - Includes** and **Scope - Excludes**.

## Example Epic

```markdown
---

**Objective**: 

Enable customers to track the environmental impact of their purchases by displaying a sustainability dashboard that shows their carbon footprint, water usage, and recyclable material percentage across all orders.

---

**Success Criteria**:

| Success Criteria |
| -- |
| Dashboard displays accurate sustainability metrics for all customer orders from the past 12 months |
| Users can filter metrics by time period (month, quarter, year) |
| Sustainability data updates within 24 hours of order completion |
| Dashboard loads within 3 seconds for up to 500 orders |
| Mobile and desktop versions display all metrics clearly |

---

**Scenarios**

| Scenarios |
| -- |
| **View overall sustainability metrics** |
| **Given** I am a logged-in customer with past orders, **When** I navigate to "My Sustainability Dashboard", **Then** I see my total carbon footprint, water usage, and recyclable material percentage. |
| **Filter by time period** |
| **Given** I am on the sustainability dashboard, **When** I select "Last 3 months" from the time filter, **Then** metrics are recalculated showing only orders from that period. |
| **Compare with average** |
| **Given** I view my metrics, **When** the dashboard loads, **Then** I see a comparison with the average customer's sustainability metrics. |

---

**Figma / Designs**

* https://figma.com/sustainability-dashboard-v2
* https://figma.com/mobile-sustainability-view

---

**Scope - Includes**:

- Display carbon footprint per order and cumulative
- Display water usage metrics
- Display recyclable material percentage
- Time-based filtering (month, quarter, year)
- Comparison with average customer metrics
- Mobile and desktop responsive design
- Historical data for past 12 months

---

**Scope - Excludes**:

- Real-time sustainability tracking during order placement
- Sustainability recommendations or tips
- Social sharing of sustainability metrics
- Sustainability scores for individual products
- Export to PDF functionality
- Integration with third-party carbon offset programs

---

**Observability**

* Track dashboard view count per user segment
* Measure time spent on sustainability dashboard
* Monitor dashboard load time and performance
* Track filter usage patterns (which time periods are most viewed)
* Measure correlation between dashboard views and purchase behavior
* Track error rates in sustainability data calculation

---

**Feature Flag**

* Required: Yes
* Department level: Can be enabled per product vertical (e.g., Women, Men, Kids)
* Where applied: FE (web and mobile apps), BE (data aggregation service)
* Default production state: Disabled
* Dependencies: Requires product sustainability data to be populated (85%+ coverage required)
* Rollout plan: 
  - Phase 1: Beta users (1%)
  - Phase 2: Eco-conscious segment (10%)
  - Phase 3: Full rollout (100%)

---

**Notes**: 

**Technical considerations:**
- Sustainability data calculation requires integration with product catalog sustainability attributes
- Historical data migration needed for existing orders (12 months back)
- Caching strategy required for performance (dashboard data refresh every 24h)

**Dependencies:**
- Product catalog must have sustainability attributes (carbon, water, materials) for 85%+ of products
- Order history service must expose sustainability data via API
- Mobile apps need to be version 2.5+ to support dashboard UI

**Risks:**
- Data accuracy depends on supplier-provided sustainability information
- Incomplete data for older orders may affect user trust
- Performance issues if querying large order histories without proper indexing

**Sequencing:**
1. Complete product sustainability data enrichment
2. Implement backend aggregation service
3. Build frontend dashboard (web first, then mobile)
4. Run beta test with eco-conscious user group
5. Full rollout with marketing campaign
```

## Breakdown Strategy

After presenting the epic, offer to break it down:

### Suggested Breakdown Approach

**Epic → User Stories / Technical Improvements / Spikes**

Example breakdown for the sustainability dashboard epic:

1. **User Stories:**
   - As a customer, I want to view my carbon footprint so that I understand my environmental impact
   - As a customer, I want to filter metrics by time period so that I can track my progress
   - As a customer, I want to compare my metrics with average so that I can gauge my performance

2. **Technical Improvements:**
   - Implement sustainability data aggregation service
   - Create caching layer for dashboard performance
   - Add sustainability attributes to product catalog schema

3. **Spikes:**
   - Research optimal data refresh strategy for sustainability metrics
   - Investigate third-party sustainability data validation services
   - Prototype mobile dashboard layout options

4. **Design:**
   - Design desktop dashboard UI
   - Design mobile dashboard UI
   - Create visual comparison charts for metrics

## Common Pitfalls to Avoid

❌ **Vague objective**: "Improve sustainability features"
✅ **Clear objective**: "Enable customers to track environmental impact with a sustainability dashboard showing carbon, water, and materials metrics"

❌ **No scope boundaries**: Including everything related to sustainability
✅ **Clear scope**: Explicitly list includes/excludes to prevent scope creep

❌ **Missing observability**: No mention of metrics
✅ **Defined metrics**: Track dashboard views, time spent, correlation with behavior

❌ **Unclear feature flag strategy**: "We'll use a flag"
✅ **Detailed strategy**: Where applied, default state, rollout phases, dependencies

❌ **Epic too large**: Combining multiple major features
✅ **Right-sized epic**: Focused on one cohesive feature that can be completed in 1-3 sprints
