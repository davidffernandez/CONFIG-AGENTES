# Tech Improvement Template

## Process

Whenever a tech improvement is requested or produced, follow this process:

1. **Validate clarity** of: need, benefit, acceptance criteria scope. If missing or ambiguous, **ask first**.
2. **Produce Jira-ready description in Spanish**. UI literals introduced must be bilingual (EN + ES) in notes or dedicated subsection.
3. **Show for validation** before persisting.
4. **Persist only after explicit approval**.
5. **Evaluate if the tech improvement is for Kafka/PIPE event** publication or consumption from user input. If so:
   - Present the table empty and ask to confirm endpoints, db tables, event types, async specification, schema fields, asyncAPI specification fields, scenarios, dependencies.
   - Don't display the section "Acceptance Criteria" but display the section **EVENT SECTION**.
6. **Evaluate if the tech improvement is focused on creating or modifying a REST API**. If so:
   - Don't display the section "Acceptance Criteria" but display the section **REST API SECTION**.
   - REST API refinement is detected when the user mentions:
     * HTTP verbs (GET, POST, PATCH, PUT, DELETE)
     * Endpoints (/api/v1/...)
     * Request/response bodies
     * API permissions, scopes or versioning
   - If REST API refinement is detected:
     * Include the [REST API SECTION]
     * Display one **Endpoint** section for each endpoint involved.
     * Display one only one **REST API Endpoints Definition** section having one row per endpoint in the table.
     * Ask explicitly for each request body parameter if mandatory or optional. Default value if applicable.
     * Clarify on the response body if all fields are always returned or only under certain conditions.
     * Do NOT remove Kafka / PIPE evaluation
     * REST API and Event sections can coexist if applicable

## Jira Tech Improvement Description Template

```markdown
**Is this a tech debt?**: 
Yes/No - <explanation>

**Why is this change needed? (actual problem)**: 

**What should happen once this tech improvement is finished? (expected outcome)**: 

**Does it have a direct impact on the user or is it transparent for them?**:
* Yes/No - <explanation> 

**Feature Flag**:
* Is a feature flag required? Yes/No - <explanation>

**Acceptance Criteria**
| Acceptance Criteria |
| ------------------- |
| |
```

## EVENT SECTION

This section is **only for technical improvements that generate or consume events**.

```markdown
---

**EVENT SECTION**
This section is only for technical improvements that generate or consume events.

**AsyncAPI Specification**:
* Topic:
* Message:
* Schema:
* Envelope:

**Schema Fields**:
[List all schema fields with types and descriptions]

**Scenarios in which the event should be emitted/consumed**:

| Scenarios |
| --------- |
|           |

**EVENT GENERATOR Event Flow Mapping Table (Flow, Endpoint, DB Tables, Event Type, Operation)**:
| Flow | Endpoint | DB Tables | Event Type | Operation |
|------|----------|-----------|------------|-----------|
|      |          |           |            |           |
| x | {{POST /api/v1/x}} | {{configuracion_x}} | {{x_ConfigurationCreated}} | {{CREATE}} |

**EVENT CONSUMER Event Table (Flow, Event, Fields for data projection)**:
| Flow | Event | Fields for data projection |
|------|-------|---------------------------|
|      |       |                           | 
| x | {{X_DomainEventV4}} | {{xId, x.groupKeyAttributes}} |

**Dependencies**: 
(Examples: Kafka infra configured for the topic, Schema x in Schema Registry, Actual Repository X to extend event publication.)

---
```

## REST API SECTION

This section is **only for technical improvements that create or modify REST APIs**.

```markdown
---

**REST API SECTION**
This section is only for technical improvements that create or modify REST APIs.

**REST API Best Practices Checklist**

| # | Rule | Value |
|---|------|------------------|
| 1 | API is included in the official product API list (or SA has been contacted) | Yes / No |
| 2 | API is versioned using URL strategy (e.g. `/api/v1/...`) | Yes / No |
| 3 | API is published in Janus without `projectId` prefix | Yes / No |
| 4 | OAuth scopes are defined and documented | Yes / No |
| 5 | API Type | **Application / Shell / Kernel** |
| 6 | All external aggregates/entities use a unique identifier (UUID, TSID, or agreed convention) | Yes / No |
| 7 | Proper cache headers are defined (if applicable) | Yes / No / N/A |
| 8 | Idempotency has been applied where possible | Yes / No / N/A |

**API Overview**
* API Name:
* API Type: Application / Shell / Kernel
* Base Path (versioned): /api/v1/...
* Target Consumer: Application / Domain Service
* Authentication: OAuth2
* OAuth Scopes:

**Endpoint**
* Method: GET / POST / PATCH / PUT / DELETE
* Path: /api/v1/...
* Short functional description of what this endpoint does:

**REST API Endpoints Definition**

| Method | Path | Description | Query Parameters | Request Body | Response Body |
|--------|------|-------------|------------------|--------------|---------------|
| GET    | /items  | Obtiene la lista de items | `limit`: (number) Número de items.<br>`offset`: (number) offset. | N/A | `[ { "id": 1, "name": "Item 1" }, { "id": 2, "name": "Item 2" } ]` |
| POST   | /items  | Crea un nuevo item | N/A | `{ "name": "New Item" }` | `{ "id": 3, "name": "New Item" }` |

---
```

## Additional Rules

- **Always ask** if the improvement involves Events or REST APIs to determine which sections to include.
- **Bilingual UI literals**: Any new UI text must be provided in both English and Spanish.
- **Feature flags**: Always ask if a feature flag is required and where it applies.
- **Tech debt identification**: Clearly state if this is paying down tech debt or new development.
- **User impact**: Explicitly state whether users will see changes or if it's transparent.
- **Request/Response details**: For APIs, ask about mandatory vs optional parameters and conditional response fields.
- Both **Event and REST API sections can coexist** if the improvement involves both.

## Example: Event-Based Tech Improvement

```markdown
**Is this a tech debt?**: 
No - This is new functionality to enable event-driven notifications.

**Why is this change needed? (actual problem)**: 
Currently, when a product configuration is updated, downstream services are not notified in real-time, causing stale data and manual refresh requirements.

**What should happen once this tech improvement is finished? (expected outcome)**: 
Downstream services automatically receive notifications when product configurations change, ensuring data consistency without manual intervention.

**Does it have a direct impact on the user or is it transparent for them?**:
* Transparent - Users will experience faster data synchronization, but won't see any UI changes.

**Feature Flag**:
* Is a feature flag required? Yes - Applied at BE level to control event publishing during rollout.

---

**EVENT SECTION**

**AsyncAPI Specification**:
* Topic: product.configuration.events
* Message: ProductConfigurationUpdated
* Schema: product-configuration-v1
* Envelope: CloudEvents v1.0

**Schema Fields**:
- `productId` (string, UUID): Unique product identifier
- `configurationKey` (string): Configuration parameter name
- `oldValue` (string): Previous configuration value
- `newValue` (string): New configuration value
- `updatedBy` (string): User ID who made the change
- `updatedAt` (timestamp): When the change occurred
- `version` (integer): Configuration version number

**Scenarios in which the event should be emitted/consumed**:

| Scenarios |
| --------- |
| Event is emitted when product configuration is updated via admin panel |
| Event is emitted when bulk configuration changes are applied |
| Event is NOT emitted for temporary/draft configuration changes |

**EVENT GENERATOR Event Flow Mapping Table**:

| Flow | Endpoint | DB Tables | Event Type | Operation |
|------|----------|-----------|------------|-----------|
| Update single config | POST /api/v1/products/{id}/configuration | product_configuration | ProductConfigurationUpdated | UPDATE |
| Bulk config update | POST /api/v1/products/configuration/bulk | product_configuration | ProductConfigurationUpdated | UPDATE |

**Dependencies**: 
- Kafka infrastructure configured for topic `product.configuration.events`
- Schema `product-configuration-v1` registered in Schema Registry
- Product configuration repository extended to publish events after successful DB writes
- CloudEvents SDK integrated for envelope formatting

---
```

## Example: REST API Tech Improvement

```markdown
**Is this a tech debt?**: 
No - This is a new API to expose product search functionality.

**Why is this change needed? (actual problem)**: 
External partners need to search our product catalog but currently have to scrape our website, causing performance issues and data inconsistencies.

**What should happen once this tech improvement is finished? (expected outcome)**: 
Partners can use a documented API to search products with filters, pagination, and sorting, reducing load on our website and providing consistent data.

**Does it have a direct impact on the user or is it transparent for them?**:
* Transparent - This API is for partners, end users won't see any changes.

**Feature Flag**:
* Is a feature flag required? Yes - Applied at BE level to control API availability per partner.

---

**REST API SECTION**

**REST API Best Practices Checklist**

| # | Rule | Value |
|---|------|------------------|
| 1 | API is included in the official product API list (or SA has been contacted) | Yes |
| 2 | API is versioned using URL strategy (e.g. `/api/v1/...`) | Yes |
| 3 | API is published in Janus without `projectId` prefix | Yes |
| 4 | OAuth scopes are defined and documented | Yes |
| 5 | API Type | **Application** |
| 6 | All external aggregates/entities use a unique identifier (UUID, TSID, or agreed convention) | Yes |
| 7 | Proper cache headers are defined (if applicable) | Yes |
| 8 | Idempotency has been applied where possible | N/A |

**API Overview**
* API Name: Product Search API
* API Type: Application
* Base Path (versioned): /api/v1/products
* Target Consumer: External Partner Applications
* Authentication: OAuth2
* OAuth Scopes: `products:read`, `products:search`

**REST API Endpoints Definition**

| Method | Path | Description | Query Parameters | Request Body | Response Body |
|--------|------|-------------|------------------|--------------|---------------|
| GET | /products/search | Search products with filters | `q`: (string, optional) Search query<br>`category`: (string, optional) Category filter<br>`minPrice`: (number, optional) Min price<br>`maxPrice`: (number, optional) Max price<br>`limit`: (number, required) Max results (1-100)<br>`offset`: (number, optional) Pagination offset | N/A | `{ "total": 150, "results": [{ "id": "uuid", "name": "Product Name", "price": 29.99, "category": "Clothing", "inStock": true }], "nextOffset": 20 }` |
| GET | /products/{id} | Get single product by ID | None | N/A | `{ "id": "uuid", "name": "Product Name", "description": "...", "price": 29.99, "category": "Clothing", "inStock": true, "images": ["url1", "url2"] }` |

**Endpoint Details**

**Endpoint 1: Search Products**
* Method: GET
* Path: /api/v1/products/search
* Description: Search products with optional filters for category, price range, and text query. Results are paginated.

**Query Parameters:**
- `q` (string, optional): Full-text search query
- `category` (string, optional): Filter by category slug
- `minPrice` (number, optional): Minimum price filter
- `maxPrice` (number, optional): Maximum price filter
- `limit` (number, required): Maximum results per request (1-100, default: 20)
- `offset` (number, optional): Pagination offset (default: 0)

**Response:**
- Always returns: `total`, `results` array, `nextOffset`
- Each result includes: `id`, `name`, `price`, `category`, `inStock`
- Extended fields (images, description) only returned if `include=details` query param is set

**Endpoint 2: Get Product by ID**
* Method: GET
* Path: /api/v1/products/{id}
* Description: Retrieve detailed information for a single product by its unique ID.

**Response:**
- Always returns: `id`, `name`, `price`, `category`, `inStock`
- Conditionally returns: `images` (if available), `description` (if not empty), `variants` (if product has variants)

---
```

## Example: Combined Events + REST API

```markdown
**Is this a tech debt?**: 
No - New feature to enable real-time order status updates via API and events.

**Why is this change needed? (actual problem)**: 
Partners need to track order status in real-time but currently rely on polling our API every minute, causing unnecessary load.

**What should happen once this tech improvement is finished? (expected outcome)**: 
Partners can subscribe to order status events via webhook and also query order status via REST API when needed.

**Does it have a direct impact on the user or is it transparent for them?**:
* Transparent - Partners will have better integration, users won't see changes.

**Feature Flag**:
* Is a feature flag required? Yes - Controls both event publishing and API availability per partner.

---

**EVENT SECTION**

**AsyncAPI Specification**:
* Topic: orders.status.events
* Message: OrderStatusChanged
* Schema: order-status-v1
* Envelope: CloudEvents v1.0

**Schema Fields**:
- `orderId` (string, UUID): Unique order identifier
- `previousStatus` (string): Previous order status
- `newStatus` (string): New order status
- `changedAt` (timestamp): When status changed
- `reason` (string, optional): Reason for status change

**Scenarios in which the event should be emitted/consumed**:

| Scenarios |
| --------- |
| Event is emitted when order status changes in fulfillment system |
| Event is emitted when customer cancels order |
| Event is NOT emitted for internal status checks that don't change state |

**EVENT GENERATOR Event Flow Mapping Table**:

| Flow | Endpoint | DB Tables | Event Type | Operation |
|------|----------|-----------|------------|-----------|
| Fulfillment update | POST /api/v1/orders/{id}/status | orders | OrderStatusChanged | UPDATE |

**Dependencies**: 
- Kafka topic configured
- Schema registered
- Webhook delivery system for partner subscriptions

---

**REST API SECTION**

**REST API Best Practices Checklist**

| # | Rule | Value |
|---|------|------------------|
| 1 | API is included in the official product API list | Yes |
| 2 | API is versioned using URL strategy | Yes |
| 3 | API is published in Janus without `projectId` prefix | Yes |
| 4 | OAuth scopes are defined and documented | Yes |
| 5 | API Type | **Application** |
| 6 | All external aggregates/entities use unique identifiers | Yes |
| 7 | Proper cache headers are defined | Yes |
| 8 | Idempotency has been applied | Yes |

**API Overview**
* API Name: Order Status API
* API Type: Application
* Base Path: /api/v1/orders
* Target Consumer: External Partner Applications
* Authentication: OAuth2
* OAuth Scopes: `orders:read`, `orders:status`

**REST API Endpoints Definition**

| Method | Path | Description | Query Parameters | Request Body | Response Body |
|--------|------|-------------|------------------|--------------|---------------|
| GET | /orders/{id}/status | Get current order status | None | N/A | `{ "orderId": "uuid", "status": "shipped", "updatedAt": "timestamp" }` |

---
```

## Common Pitfalls to Avoid

❌ **Vague problem**: "The system is slow"
✅ **Clear problem**: "API response time exceeds 2 seconds due to N+1 query issue"

❌ **Missing event details**: "Publish an event when something happens"
✅ **Complete event spec**: AsyncAPI spec, schema fields, scenarios, dependencies

❌ **Incomplete API definition**: Only listing endpoints
✅ **Full API spec**: Methods, paths, parameters (with types), request/response bodies, mandatory vs optional

❌ **No feature flag strategy**: Assuming direct deployment
✅ **Clear flag strategy**: Where applied, default state, rollout plan

❌ **Unclear user impact**: Not stating if users see changes
✅ **Explicit impact**: "Transparent to users" or "Users will see faster load times"
