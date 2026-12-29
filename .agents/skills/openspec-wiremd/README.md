# Visual UI Specification with OpenSpec and WireMD

## Purpose

This concept establishes a human-readable and agent-processable specification of a user interface, independent of its implementation in Angular, React, Svelte or another framework. It describes the expected functional and visual outcome, not the implementation steps or internal component architecture.

| Technology | Responsibility |
|---|---|
| OpenSpec | Functional requirements and scenarios defining properties, dependencies, interactions and behavior. |
| WireMD | Visual structure, element types, identifiers, arrangement and grouping. |
| OpenAPI | Authoritative REST contract for remote data retrieval and persistence. |

An authoritative OpenAPI specification is a required input when creating or maintaining the UI specification. Domain specifications supply business rules and invariants that are independent of presentation.

The terms SHALL and SHALL NOT express mandatory rules; SHOULD expresses a recommendation; MAY expresses an option. The conventions below are project-specific extensions to OpenSpec, not native language constructs.

## Conceptual model

**One UI OpenSpec requirement = one building block = one canonical route.**

| Term | Responsibility |
|---|---|
| Capability | Groups related functional building blocks in an OpenSpec specification. |
| Building block | Self-contained functional unit with a defined purpose. |
| Building block type | Form or table (with optional pagination). |
| Route | Unique identifier and canonical address of a building block. |
| Layout | Visual structure expressed using WireMD. |
| Element | Individually identifiable visual or functional unit in a layout. |
| Scenario | Defines properties, dependencies, interactions or behavior. |
| REST operation | Authoritative remote communication contract defined by OpenAPI. |

```text
Application
  Capability (OpenSpec specification)
    Building block (OpenSpec requirement named by route)
      Building block type
      Layout
        Elements
      Scenarios
```

Every building block has exactly one layout.

## Capability and building block

A capability represents a coherent functional area, such as contact management, product management or retail sales. Each building block SHALL belong to exactly one owning capability and MAY navigate to building blocks in other capabilities.

A building block enables a user to accomplish a defined purpose. It is the primary unit of UI specification, not necessarily a page, HTML element or framework component. It may depend on invocation parameters, authentication, existing business objects, remote data or declared state.

Every building block SHALL:

- Be represented by exactly one OpenSpec requirement named by its canonical route.
- Declare its type in `buildingBlock.properties` and state its functional purpose.
- Provide exactly one layout.
- Define its properties, dependencies, interactions and behavior through scenarios.
- Declare applicable entry conditions, data sources, state and navigation.
- Remain independent of implementation frameworks.

An implementation component does not automatically constitute a new building block.

## Building block types

| Type | Purpose | Composition |
|---|---|---|
| Form | Present, collect, validate or modify resource items. | One layout and associated scenarios. |
| Table | Present and interact with a resource collection. | One layout containing a central table element and associated scenarios. |

The type describes the overall functional purpose, not the permitted element types. A form may contain a table element. A read-only viewer is a form. Pagination, sorting, filtering and selection are optional table capabilities, not building block types.

### Form

A form consists of a WireMD layout, identifiable elements and scenarios.

| Route | Purpose |
|---|---|
| `/contact/new` | Create a contact. |
| `/contact/{contactId}` | View a contact. |
| `/contact/{contactId}/edit` | Edit contact base data. |
| `/contact/{contactId}/address/edit` | Edit contact address. |
| `/retail/sale/{saleId}` | View a sale. |
| `/retail/sale/new` | Create a sale using a form. |

A form SHALL define its initial data, data bindings, available actions and applicable validation. An editable form SHALL define persistence and cancellation where applicable. A read-only form SHALL NOT offer unintended modification capabilities. A form editing a subset of a business object SHALL preserve data outside its declared modification scope. Remote resource item operations SHALL be specified in an OpenAPI contract. Stale responses SHALL NOT overwrite newer results.

### Table

A table building block presents a collection and provides controls for interacting with it. 

The central table element SHALL define its columns, stable row identity, data source and applicable loading, empty and error states. Each identifiable column and row action has its own scenarios.

Where supported, pagination SHALL define page boundaries, page sizes and total-count semantics; sorting SHALL define supported columns, directions and deterministic ordering; filtering SHALL define criteria and matching semantics. Changes to sorting or filtering SHALL define their impact on pagination. Selection SHALL define its scope and behavior across page changes. Remote resource collection operations SHALL be specified in an OpenAPI contract. Stale responses SHALL NOT overwrite newer results.

## Route

A route is the globally unique identifier and canonical browser address of a building block. It is used directly as the OpenSpec requirement name. No additional building block identifier is needed.

### Anatomy of a route

```text
/contact/{contactId}/edit
|-------|-----------|---|
    |          |       +-- Functional purpose
    |          +---------- Dynamic context
    +--------------------- Resource collection
```

| Segment | Type | Responsibility |
|---|---|---|
| `/contact` | Static | Resource collection or functional area. |
| `/{contactId}` | Dynamic | Object or invocation context. |
| `/edit` | Static | Functional purpose. |

Not every route requires all three kinds of segment.

Routes SHALL start with a slash, use lowercase kebab-case static segments and camel-case path parameters enclosed in curly braces. Static segments representing resource collections SHALL use singular nouns, even when the building block presents multiple objects. Query parameters and fragments are excluded from canonical identifiers. Routes SHALL be globally unique across capabilities; templates differing only in parameter names are equivalent. Static segments take precedence over dynamic segments; ambiguous templates SHALL NOT be introduced.

### Invocation context

Path parameters identify objects or context. Query parameters optionally represent addressable state, such as search, sorting and pagination. All supported parameters SHALL be declared in `route.properties`, including types, defaults, constraints and applicable invalid-value behavior.

```markdown
#### Scenario: route.properties

- **WHEN** the building block is requested
- **THEN** the route SHALL have:
  - pathParameters:
    - contactId:
      - type: ContactId
      - required: true
  - queryParameters: none
```

Path parameters are referenced as `route.path.contactId`. 
Query parameters are referenced as `route.query.page`.

### Navigation and lifecycle

Navigation SHALL reference an existing canonical route and supply every required path parameter explicitly. Define query-state preservation, unsaved-data handling and entry conditions where applicable. Persistence-dependent navigation occurs only after success.

```markdown
#### Scenario: contactsTable.viewContact.click

- **WHEN** viewContact is clicked within a row
- **THEN** the system SHALL navigate to /contact/{contactId}
  with:
  - contactId: row.contactId
```

Route lifecycle scenarios may define initialization, loading, guards, restoration, missing objects, errors and leaving. The `route` namespace is not a visual element.

### Building block routes versus REST endpoint paths

Building block routes identify building blocks; REST endpoint paths identify API endpoints. They are independent even when their text is identical. A building block may use zero or multiple REST operations, and an operation may serve multiple building blocks.

| Building block route | Illustrative REST operation |
|---|---|
| `/contact` | `GET /contact` |
| `/contact/new` | `POST /contact` |
| `/contact/{contactId}/edit` | `GET` and `PATCH /contact/{contactId}` |
| `/retail/sale/new` | `POST /retail/sale` |

Static resource collection segments SHALL use singular nouns in both building block routes and REST endpoint paths, even when they represent multiple objects. REST endpoint paths referenced by scenarios SHALL match the authoritative OpenAPI specification exactly. If an existing contract uses plural resource collection segments, propose an OpenAPI change to establish singular naming; do not silently rewrite references to existing operations. These operations are examples, not verified contracts. Angular and React Router may translate `{contactId}` into `:contactId`; SvelteKit may use `[contactId]`. Such translations do not change the canonical identifier.

## Layout

A layout is the visual and structural representation of a form or table, expressed using WireMD. It defines which elements exist, their types, relative arrangement, grouping and visual hierarchy.

| Concern | WireMD | OpenSpec scenarios |
|---|---|---|
| Element identity and type | Defines | References and specializes |
| Arrangement, grouping, hierarchy | Defines | |
| Display name, detailed style, accessible name | | Defines |
| Initial values, bindings, required/read-only state | | Defines |
| Visibility, availability, validation | | Defines |
| Dependencies, calculations, interactions | | Defines |
| Data sources, persistence, navigation | | Defines |

The layout is the authoritative inventory of elements. It SHALL use stable identifiers instead of display names and SHALL NOT duplicate semantic properties, contain runtime business data or prescribe HTML, CSS or framework components. Each identifiable element SHALL have its required scenarios; each element-specific scenario SHALL refer to an existing element.

A layout has no independent route. Its identity derives from the owning building block. Rearrangement normally does not require changing element identifiers or scenarios.

Example form layout (illustrative WireMD):

```wiremd
# formTitle

[firstName________] [lastName________]
[email______________________________]
[phone______________________________]
[slug_______________________________]

---
[cancel] [save]
```

Example table layout (illustrative WireMD):

```wiremd
# tableTitle
[createContact]
[searchFilter_______________________]

contactsTable
| lastName | firstName | email | actions       |
|----------|-----------|-------|---------------|
|          |           |       | [viewContact] |

[pageSize v]                     [pagination]
```

Table rows represent structural templates, not individual runtime records. WireMD syntax for table identifiers and compound elements requires parser verification.

## Element

An element is an individually identifiable visual or functional unit within a layout. It may present information, collect data, execute an action, organize other elements or represent a collection. It does not necessarily correspond to a single HTML element or component.

Every identifiable element SHALL have a stable semantic camel-case identifier, exactly one `properties` scenario and all additional scenarios required by its type and behavior. Identifiers SHALL be independent of display names, language, styling, position and runtime values.

### Element identifier

#### Informational elements

| Element type identifier | Purpose |
|---|---|
| `heading` | Heading element that defines a title or visual hierarchy. |
| `label` | Label element that provides descriptive information for another element. |
| `text` | Text element that displays static or dynamic information. |
| `badge` | Badge element that highlights a status or classification. |
| `image` | Image element that displays graphical content. |

#### Calculated elements

| Element type identifier | Purpose |
|---|---|
| `calculatedInput` | Read-only input element that displays a calculated value. |
| `calculatedText` | Text element that displays calculated information. |

#### Input elements

| Element type identifier | Purpose |
|---|---|
| `textInput` | Input element that collects single-line text. |
| `textArea` | Input element that collects multiline text. |
| `numericInput` | Input element that collects numeric values. |
| `dateInput` | Input element that collects a date. |
| `timeInput` | Input element that collects a time. |

#### Selection elements

| Element type identifier | Purpose |
|---|---|
| `dropdown` | Selection element that provides a static or dynamic picklist. |
| `radioGroup` | Selection element that provides mutually exclusive options. |
| `checkbox` | Selection element that represents a boolean value. |
| `checkboxGroup` | Selection element that allows multiple options to be selected. |

#### Action elements

| Element type identifier | Purpose |
|---|---|
| `button` | Action element that triggers a defined interaction. |
| `link` | Navigation element that references a defined target. |

#### Collection elements

| Element type identifier | Purpose |
|---|---|
| `table` | Collection element that presents data objects in rows and columns. |
| `tableColumn` | Table element that defines the presentation of a data property within a column. |
| `rowAction` | Action element that triggers an interaction in the context of a table row. |

#### Collection control elements

| Element type identifier | Purpose |
|---|---|
| `pagination` | Collection control element that enables navigation between pages. |
| `pageSizeSelector` | Selection element that controls the number of rows per page. |
| `filter` | Collection control element that restricts a collection according to defined criteria. |
| `searchInput` | Input element that restricts a collection according to textual search criteria. |

#### Structural elements

| Element type identifier | Purpose |
|---|---|
| `container` | Structural element that groups related elements. |
| `section` | Structural element that defines a functional or visual subdivision. |
| `tabGroup` | Structural element that organizes elements into selectable views. |

### Scope and qualification

Identifiers SHALL be unique within their owning scope. A compound element qualifies subordinate identifiers. A compound element owns collection-level or structural behavior; its subordinate elements own their specific behavior. Elements do not have independent canonical routes.

## Scenario

A scenario defines an aspect of the functional or presentational semantics of its owning building block, route or element. The same conventions apply to forms and tables.

### Scenario types

#### Property scenarios

Every building block and route SHALL have a properties scenario. Every identifiable element SHALL have exactly one properties scenario. Applicable properties include `displayName`, `style`, `visible`, `enabled`, `readonly`, `required`, `dataType`, `defaultValue`, `binding`, `placeholder`, `description`, `accessibleName` and `emptyDisplay`. Not all properties apply to every type. Use semantic design tokens rather than implementation-specific CSS.

```markdown
#### Scenario: firstName.properties

- **WHEN** the form is initialized
- **THEN** firstName SHALL have:
  - displayName: "First name"
  - dataType: string
  - required: true
  - readonly: false
  - visible: true
  - enabled: true
  - defaultValue: ""
  - binding: draft.firstName
  - style: default
```

#### Dependency scenarios

| Scenario type identifier | Purpose |
|---|---|
| `dependency` | Defines how the state of an element depends on the state or value of other elements or data objects. |
| `visibility` | Defines the conditions under which an element is visible or hidden. |
| `enabled` | Defines the conditions under which an element is enabled or disabled. |

Dependencies define triggers, sources, conditions, affected properties, resulting state and alternative state. They SHALL be deterministic and SHALL NOT contradict other scenarios or introduce unresolved circular dependencies.

```markdown
#### Scenario: save.dependency

- **WHEN** the validity of the form changes
- **THEN** save SHALL be enabled only if all required data is valid
  and no persistence request is pending
- **AND** save SHALL be disabled otherwise
```

A conditional customer input may be visible and required only when the selected customer type is NEW. Its dependency scenario must also define the state otherwise and whether hidden values are retained or ignored.

#### Interaction scenarios

| Scenario type identifier | Purpose |
|---|---|
| `click` | Defines the behavior triggered by clicking or activating an element, including navigation, state changes and REST operations. |
| `change` | Defines the behavior triggered by changing the value or selection of an element. |
| `select` | Defines the behavior associated with selecting or deselecting one or more data objects. |

Interactions SHALL define the triggering action, applicable preconditions, state changes, observable effects, remote operations, navigation, and applicable failure behavior.

```markdown
#### Scenario: save.click

- **GIVEN** the form is valid and no persistence request is pending
- **WHEN** save is clicked
- **THEN** the system SHALL persist the form data using the declared OpenAPI operation
- **AND** after success navigate to /contact/{contactId}
  with:
  - contactId: savedContact.contactId
```

#### Beahviour scenarios

| Scenario type identifier | Purpose |
|---|---|
| `guard` | Defines the conditions under which a building block may be entered. |
| `initialize` | Defines the initial state of a building block when it is entered. |
| `validate` | Defines the conditions under which an element value or the state of a building block is considered valid or invalid, including the corresponding validation feedback. |
| `calculate` | Defines the calculation of a derived value, including its input values, calculation rules, triggers and resulting value. |
| `load` | Defines how data is retrieved and made available when a building block is entered. |
| `state` | Defines the state maintained by a building block, including its structure, ownership and lifetime. |
| `enter` | Defines how a previously established state is restored when a building block is entered. |
| `leave` | Defines the conditions and consequences of leaving a building block. |
| `loading` | Defines the appearance and behavior of a building block or element while data is being retrieved or an operation is being executed. |
| `success` | Defines the resulting state, feedback and navigation after an operation has completed successfully. |
| `failure` | Defines the resulting state, feedback and recovery behavior after an operation has failed or a resource identified by a route parameter does not exist. |

Behavior scenarios SHALL define initialization, validation, calculation, persistence, cancellation and restoration.
Business rules SHOULD be referenced from authoritative domain requirements rather than duplicated.

```markdown
#### Scenario: email.validate

- **WHEN** email is validated
- **THEN** email SHALL be valid only if its value is not empty
  and conforms to the supported email format
- **AND** invalid values SHALL produce validation feedback

#### Scenario: save.failure

- **WHEN** persistence fails
- **THEN** the system SHALL remain in the current building block
- **AND** preserve entered data, display error feedback and allow correction or retry
```

#### Collection scenarios

| Scenario type identifier | Purpose |
|---|---|
| `sorting` | Defines the available sorting criteria, sorting directions, default sorting and behavior when sorting changes. |
| `filtering` | Defines the available filtering criteria, matching rules and behavior when filtering changes. |
| `paginate` | Defines the pagination behavior of a collection, including page boundaries, page size and navigation between pages. |
| `empty` | Defines the appearance and behavior of a building block or element when no data or selection options are available. |

### Scenario vocabulary and coverage

| Owner | Required scenarios | Additional scenarios where requested |
|---|---|---|
| Building block | `properties` | `initialize`, `state`, `validate`, `failure` |
| Route | `properties` | `initialize`, `load`, `guard`, `enter`, `leave`, `success`, `failure` |
| Calculated value | `properties`, `calculate` | `dependency`, `success`, `failure` |
| Heading | `properties` | `dependency` |
| Label | `properties` | `dependency` |
| Badge | `properties` | `dependency` |
| Input | `properties`, `validate` | `change`, `dependency`, `success`, `failure` |
| Text | `properties` | `dependency` |
| Textarea | `properties`, `validate` | `dependency`, `change`, `success`, `failure` |
| Dropdown | `properties`, `initialize`, `change` | `dependency`, `validate`, `loading`, `empty`, `success`, `failure` |
| Radio group | `properties`, `initialize`, `change` | `dependency`, `validate`, `loading`, `empty`, `success`, `failure` |
| Checkbox | `properties`, `initialize`, `change` | `dependency`, `validate` |
| Checkbox group | `properties`, `initialize`, `change` | `dependency`, `validate`, `loading`, `empty`, `success`, `failure` |
| Button | `properties`, `click` | `dependency`, `success`, `failure` |
| Link | `properties`, `click` | `dependency`, `success`, `failure` |
| Image | `properties`, `initialize` | `dependency`, `loading`, `empty`, `success`, `failure` |
| Table | `properties`, `initialize`, `change` | `dependency` |, `load` | `sorting`, `filtering`, `select`, `loading`, `empty`, `success`, `failure` |
| Column | `properties` | `dependency` |
| Pagination | `properties`, `initialize`, `change` | `dependency` |, `change` | `dependency` |
| Container | `properties` | `dependency` |
| Section | `properties` | `dependency` |
| Tab group | `properties`, `initialize`, `change` | `dependency` |

Additional scenarios become mandatory when the corresponding functionality exists. A remote dropdown requires loading, empty and error behavior. A sortable table requires sorting semantics. Optional input validation may explicitly state that empty values are accepted and no additional constraints apply.

Scenarios SHALL be unambiguous, observable or verifiable, framework-independent and consistent with other scenarios and domain rules. Additional scenario types MAY be introduced when existing types are insufficient.

## Requirement organization and examples

Every requirement contains its canonical route, a normative statement of purpose, exactly one layout, and scenarios. Forms and tables use the same layout and scenario conventions.

### Form example

````markdown
### Requirement: /contact/{contactId}/edit

The system SHALL provide a form for editing contact base data.

```wiremd
# formTitle
[firstName________] [lastName________]
[email______________________________]
[cancel] [save]
```

#### Scenario: buildingBlock.properties

- **WHEN** the building block is accessed
- **THEN** the building block SHALL have:
  - type: form

#### Scenario: route.properties

- **WHEN** the building block is requested
- **THEN** the route SHALL require contactId of type UUID

#### Scenario: firstName.properties

- **WHEN** the form is displayed
- **THEN** firstName SHALL have:
  - displayName: "First name"
  - required: true
  - binding: draft.firstName

#### Scenario: firstName.validate

- **WHEN** firstName is validated
- **THEN** its trimmed value SHALL NOT be empty
````

### Table example

The following excerpt illustrates a paginated table. Pagination controls and query parameters are omitted for a non-paginated table. The layout and scenario coverage rules still apply.

````markdown
### Requirement: /contact

The system SHALL provide a table for browsing contacts.

```wiremd
# tableTitle
contactsTable
| lastName | firstName | email |
|----------|-----------|-------|
|          |           |       |
[pageSize v] [pagination]
```

#### Scenario: buildingBlock.properties

- **WHEN** the building block is accessed
- **THEN** the building block SHALL have:
  - type: table
  - pagination: true

#### Scenario: route.properties

- **WHEN** the building block is requested
- **THEN** the route SHALL have:
  - pathParameters: none
  - queryParameters:
    - page: {type: integer, defaultValue: 1, minimum: 1}
    - pageSize: {type: integer, defaultValue: 25, allowedValues: [10, 25, 50]}

#### Scenario: pagination.change

- **WHEN** a valid page is selected
- **THEN** the system SHALL retrieve the collection using:
  - operation: GET /contact
  - queryParameters:
    - page: route.query.page
````

## REST API integration

The authoritative OpenAPI specification is mandatory input. Remote operations SHALL be derived from it, not from backend implementation details or assumed endpoint naming. Inspect operation identifiers, methods, REST endpoint paths, parameters, request and response schemas, headers, status codes, errors and security.

A remote scenario SHOULD identify the operation (method and path) and parameter.

```markdown
#### Scenario: route.load

- **WHEN** the building block is accessed
- **THEN** the system SHALL retrieve the contact using:
  - operation: GET /contact/{contactId}
  - pathParameters:
    - contactId: route.path.contactId

#### Scenario: pointOfSale.load

- **WHEN** point-of-sale options are required
- **THEN** the system SHALL retrieve existing selectable points of sale using:
  - operation: GET /point-of-sale
- **AND** map option values from display names
```

