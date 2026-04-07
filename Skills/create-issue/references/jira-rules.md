# Jira Rules

This document describes the rules to use Atlassian Jira.

Use always this [Jira URL](https://jira.inditex.com/jira) to access to the INDITEX Jira.

## Table of contents

- [Jira Operations](#jira-operations)
  - [Creating an Issue](#creating-an-issue)
  - [Linking Issues](#linking-issues)
  - [Querying Issues](#querying-issues)
  - [Inspecting Jira Configuration](#inspecting-jira-configuration)
- [Tools to Avoid](#tools-to-avoid)

## Jira Operations

### Creating an Issue

- **Tool**: `jira_create_issue`
- **Common Parameters**:
  - `project_key`: The key of the project (e.g., `"ECOMENG"`).
  - `summary`: The title of the issue.
  - `issue_type`: The name of the issue type (see below for specifics).

#### Issue Type Specifics

##### Epic (`Épica`)

- **When to use**: An Epic is a large body of work that can be broken down into smaller stories. Use this for high-level features or initiatives that span multiple sprints and require multiple user stories to complete.
- `issue_type`: `"Épica"`
- `additional_fields`: Requires `customfield_11762` (Nombre de épica) with the same value as the `summary`.
- Never user `Epic` instead of `Épica` in order to avoid mapping fields errors.
- **Example**:

  ```json
  { "project_key": "ECOMENG", "summary": "Epic Name", "issue_type": "Épica", "additional_fields": { "customfield_11762": "Epic Name" } }
  ```

##### User Story (`Historia`)

- **When to use**: A User Story represents a feature or functionality from the end user's perspective. Use this for specific requirements that deliver value to users and can be completed within a sprint.
- `issue_type`: `"Historia"`
- **Example**:

  ```json
  { "project_key": "ECOMENG", "summary": "User Story Title", "issue_type": "Historia" }
  ```

##### Initiative (`Initiative`)

- **When to use**: An Initiative is a collection of epics that drive towards a common goal. Use this for large-scale business objectives that encompass multiple epics and span across multiple quarters or releases.
- `issue_type`: `"Initiative"`
- **Example**:

  ```json
  { "project_key": "ECOMENG", "summary": "Initiative Title", "issue_type": "Initiative" }
  ```

##### Spike (`Spike`)

- **When to use**: A Spike is used for research, investigation, or proof-of-concept work. Use this when you need to explore technical solutions, gather information, or investigate unknowns before implementing a feature.
- `issue_type`: `"Spike"`
- **Example**:

  ```json
  { "project_key": "ECOMENG", "summary": "Spike Title", "issue_type": "Spike" }
  ```

##### Strategic Theme (`Strategic Theme`)

- **When to use**: A Strategic Theme represents high-level business strategies or themes that guide the direction of multiple initiatives. Use this for overarching business goals that influence multiple projects and teams.
- `issue_type`: `"Strategic Theme"`
- **Example**:

  ```json
  { "project_key": "ECOMENG", "summary": "Strategic Theme Title", "issue_type": "Strategic Theme" }
  ```

##### Task (`Task`)

- **When to use**: A Task represents work that needs to be done but doesn't fit into the user story format. Use this for technical tasks, administrative work, or any work item that doesn't deliver direct user value but is necessary for the project.
- `issue_type`: `"Task"`
- **Example**:

  ```json
  { "project_key": "ECOMENG", "summary": "Task Title", "issue_type": "Task" }
  ```

##### Bug (`Bug`)

- **When to use**: A Bug represents a defect or issue in existing functionality that needs to be fixed. Use this when something is not working as expected or when there's an error in the current system.
- `issue_type`: `"Bug"`
- `additional_fields`: Requires `customfield_10824` (Bug Environment) to be set.
- **Example**:

  ```json
  { "project_key": "ECOMENG", "summary": "Bug Title", "issue_type": "Bug", "additional_fields": "{\\\"customfield_10824\\\": {\\\"value\\\": \\\"Produccion\\\"}}" }
  ```

##### Sub-task (`Sub-task`)

- **When to use**: A Sub-task represents a smaller unit of work that is part of a larger story, task, or bug. Use this to break down larger work items into manageable pieces that can be assigned to different team members.
- **Note**: Use the `jira` MCP server for creating sub-tasks.
- `issue_type`: `"Sub-task"`
- `additional_fields`: Requires the `parent` field with the parent issue key as a string.
- **Example**:

  ```json
  { "project_key": "ECOMENG", "summary": "Sub-task Title", "issue_type": "Sub-task", "additional_fields": { "parent": "ECOMENG-1001" } }
  ```

##### KPI (`KPI`)

- **When to use**: A KPI (Key Performance Indicator) issue type is used to track metrics and performance indicators related to a feature or project. Use this as a sub-task to monitor and measure success criteria.
- **Note**: This is a sub-task type. Use the `jira` MCP server for creation.
- `issue_type`: `"KPI"`
- `additional_fields`: Requires the `parent` field with the parent issue key as a string.
- **Example**:

  ```json
  { "project_key": "ECOMENG", "summary": "KPI Title", "issue_type": "KPI", "additional_fields": { "parent": "ECOMENG-1001" } }
  ```

##### Design (`Design`)

- **When to use**: A Design UX/UI is an issue type used for design tasks related to user experience and interface design. Use this for creating mockups, wireframes, prototypes, design specifications, or any UX/UI related work.
- `issue_type`: `"Design"`
- **Example**:

  ```json
  { "project_key": "ECOMENG", "summary": "[UX/UI] Design Title", "issue_type": "Design" }
  ```

##### Petición de Negocio (`Petición de Negocio`)

- **When to use**: A Business Request represents a formal request from business stakeholders for new functionality, changes, or improvements. Use this for business-driven requirements that need to be evaluated and potentially implemented.
- **Note**: This issue type is specific to certain projects, such as `PGCOMERC`.
- `issue_type`: `"Petición de Negocio"`
- `additional_fields`: Requires `customfield_16362` (Dominio Negocio Zara.com Principal) and `customfield_14464` (Tipo de Petición Negocio Meccano).
- **Example**:

  ```json
  { "project_key": "PGCOMERC", "summary": "Petición de Negocio Title", "issue_type": "Petición de Negocio", "additional_fields": "{\\\"customfield_16362\\\": {\\\"value\\\": \\\"Commercial Management\\\"}, \\\"customfield_14464\\\": {\\\"value\\\": \\\"Evolutivo\\\"}}" }
  ```



#### Field Mappings

- **Status (`status`)**:
  - `Open`, `Analyzing`, `Backlog`, `Ready to Start`, `Prioritized`, `In Progress`, `Ready to Verify`, `Deployed`, `Closed`, `Epic Refinement`, `Discarded`, `To deploy`, `Delayed`.
- **Priority (`priority`)**:
  - `A++(Bloqueo)`, `A+(Crítico)`, `A(Muy Importante)`, `B(Importante)`, `C(Menor)`, `D(Trivial)`.

#### Custom Field IDs

The following custom fields are commonly used in JQL queries:

- **Vertical Owner (`cf[42960]`)**:
  - Also referred to as: "Owner", "Dueños"
  - Use in JQL: `"Vertical Owner" = 'VALUE'` or `cf[42960] = 'VALUE'`
  - **Example**:

   ```json
  { "additional_fields": { "customfield_42960": "Producto Terminado" } }
  ```

- **Affected Product Verticals (`cf[44260]`)**:
  - Also referred to as: "Verticales Afectadas", "Afectados", "Affected"
  - Use in JQL: `"Affected Product Verticals" = 'VALUE'` or `cf[44260] = 'VALUE'`
- **Parent Link (`cf[21073]`)**:
  - Used for linking to parent issues
  - Use in JQL: `"Parent Link" = 'ISSUE-KEY'` or `cf[21073] = 'ISSUE-KEY'`
- **Jira Product Discovery Link (`cf[51460]`)**:
  - Used for linking to Jira Product Discovery
  - Use in JQL: `"Jira Product Discovery Link" IS NOT EMPTY` or `cf[51460] IS NOT EMPTY`
 - **Product/Enabler - Principal (`cf[43462]`)**:
  - Also referred to as: "Producto Principal"
  - Description: Product that creates the initiative
  - Use in JQL: `"Product/Enabler - Principal" = 'VALUE'` or `cf[43462] = 'VALUE'`
- **Products/Enablers - Affected (`cf[43463]`)**:
  - Also referred to as: Productos Afectados"
  - Description: Products that need to develop in order to deliver the initiative
  - Use in JQL: `"Products/Enablers - Affected" = 'VALUE'` or `cf[43463] = 'VALUE'`
- **Portfolio Priority (`cf[45761]`)**:
  - Also referred to as: "Priority"
  - Description: Strategic priority of the initiative’s area
  - Use in JQL: `"Portfolio Priority" = 'VALUE'` or `cf[45761] = 'VALUE'`: `"Portfolio Priority" = 'VALUE'` or `cf[45761] = 'VALUE'`
  - **Example**:

    ```json
  { "additional_fields": { "customfield_45761": "Agreed" } }
  ```

### Linking Issues

- To link an issue to a parent (e.g., a User Story to an Epic), the child issue must already be created.
- **Tool**: `jira_update_issue`
- **Parameters**:
  - `issue_key`: The key of the child issue.
  - `fields`: A JSON object with a `parent` field, which in turn contains an object with the parent's `key`.
- **Example**:

  ```json
  { "issue_key": "ECOMENG-1004", "fields": { "parent": { "key": "ECOMENG-1003" } } }
  ```

### Querying Issues

#### Search with JQL

- **Tool**: `jira_search`
- **Parameters**:
  - `jql`: A JQL query string.
- **Example**:

  ```json
  { "jql": "summary ~ '\"for Cline Rules\"'" }
  ```

#### Get Issue Details

- **Tool**: `jira_get_issue`
- **Parameters**:
  - `issue_key`: The key of the issue to retrieve.
  - `fields`: (Optional) A comma-separated list of fields to return, or `*all`.
- **Example**:

  ```json
  { "issue_key": "ECOMENG-969", "fields": "*all" }
  ```

Standard and Custom fields Used in Jira

In addition to the fields already documented, the following standard and custom fields are frequently used in real Jira issues and should be considered when creating or updating issues:

**Standard fields:**

- `description`: Detailed description of the issue.
- `reporter`: User who created the issue.
- `assignee`: User assigned as responsible for the issue.
- `created`: Creation date.
- `updated`: Last update date.
- `resolution`: Resolution status (e.g., Fixed, Won't Fix).
- `resolutiondate`: Date when the issue was resolved.
- `duedate`: Task due date.
- `labels`: Free-form tags for classification.
- `components`: Affected components.
- `environment`: Information about the environment where the problem occurs.
- `fixVersions`: Versions where the issue is fixed.
- `versions`: Affected versions.
- `issuelinks`: Links to other issues (blocks, depends on, etc).
- `parent`: Parent issue (for sub-tasks).
- `priority`: Issue priority.
- `status`: Current status.
- `summary`: Issue title.
- `project`: Project to which the issue belongs.

**Most relevant custom fields:**

- `customfield_10824` (Bug Environment): Environment where the bug was detected. Required for bugs.
- `customfield_11762` (Epic Name): Name of the epic. Required for epics.
- `customfield_16362` (Main Zara.com Business Domain): Business domain. Required for Business Request.
- `customfield_14464` (Meccao Business Request Type): Request type. Required for Business Request.
- `customfield_42960` (Vertical Owner): Vertical owner. Used in JQL and for classification.
- `customfield_44260` (Affected Product Verticals): Affected verticals. Used in JQL and for classification.
- `customfield_21073` (Parent Link): Link to parent issue (for advanced hierarchy).
- `customfield_51460` (Jira Product Discovery Link): Link to Product Discovery ideas.
- `customfield_10100` (Epic Link): Link to epic (in legacy projects).
- `customfield_10008` (Story Points): Story points for agile estimation.
- `customfield_10009` (Sprint): Assigned sprint.
- `customfield_10010` (Flagged): Mark as blocked issue.
- `customfield_10011` (Rank): Relative order in the backlog.
- `customfield_10012` (Parent): Link to parent issue (sub-tasks).

**Example of using custom fields in additional_fields:**

```json
{
  "additional_fields": {
    "customfield_10824": { "value": "Production" },
    "customfield_10008": 5,
    "customfield_10009": 42
  }
}
```

> **Note:** The names and required status of custom fields may vary by project. Always check your Jira configuration or use the API to get the current list of fields.
### Inspecting Jira Configuration

#### Search for Fields

- **Tool**: `jira_search_fields`
- **Parameters**:
  - `keyword`: A search term to find relevant fields.
- **Example**:

  ```json
  { "keyword": "Parent" }
  ```

## Tools to Avoid

- `jira_get_all_projects`: This tool can return a very large number of projects, which can lead to context overflow and performance issues.
- `jira_get_project_issues`: Similar to the above, this can return a large number of issues. It is better to use `jira_search` with a specific JQL query to limit the results.
