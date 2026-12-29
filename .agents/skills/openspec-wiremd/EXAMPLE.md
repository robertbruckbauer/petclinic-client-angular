# Contact management

## Assumptions

The following operations are illustrative, not verified against an authoritative OpenAPI document. Before adopting this specification, verify each operation and mapping against that document. Propose OpenAPI changes for unsupported functionality rather than inventing operations.

| Operation | Assumed contract |
|---|---|
| `GET /contact` | Returns an array of contacts with contactId, firstName, lastName and email. |
| `GET /contact/{contactId}` | Returns a contact with contactId, firstName, lastName, email, phone, address and slug; 404 if absent. |
| `PATCH /contact/{contactId}` | Updates the editable fields in one request; returns 200 with the updated contact. Empty optional values are represented by null. |

Assume contactId is a string, names and email are mandatory, phone and address are optional strings, and slug is an immutable server-assigned value. Authentication, concurrency headers, precise validation constraints and error schemas must be reconciled with the actual OpenAPI contract. The list is deliberately unpaginated and has no sorting or filtering controls.

## Requirements

### Requirement: /contact

The system SHALL provide a table of contacts showing their full name and e-mail address and allowing an existing contact to be edited.

```wiremd
# tableTitle

contactsTable
| name | email | actions |
|------|-------|---------|
|      |       | [editContact] |
```

#### Scenario: buildingBlock.properties

- **WHEN** the building block is rendered
- **THEN** it SHALL have:
  - type: table
  - pagination: false
  - sorting: false
  - filtering: false

#### Scenario: route.properties

- **WHEN** the route is resolved
- **THEN** it SHALL have no path or query parameters.

#### Scenario: tableTitle.properties

- **WHEN** tableTitle is rendered
- **THEN** it SHALL have:
  - displayName: Contacts
  - style: heading-1
  - visible: true

#### Scenario: contactsTable.properties

- **WHEN** contactsTable is rendered
- **THEN** it SHALL have:
  - rowKey: contactId
  - selection: none
  - columns: [name, email, actions]
  - style: striped
  - visible: true

#### Scenario: contactsTable.load

- **WHEN** the building block is accessed or a failed retrieval is retried
- **THEN** the system SHALL retrieve contacts using:
  - operation: GET /contact
- **AND** map each returned contact to one table row, retaining contactId for row actions.

#### Scenario: contactsTable.loading

- **WHEN** contacts are being retrieved
- **THEN** the table SHALL display a loading indication and disable row actions.

#### Scenario: contactsTable.empty

- **WHEN** retrieval succeeds with no contacts
- **THEN** the table SHALL display "No contacts found" and no row actions.

#### Scenario: contactsTable.failure

- **WHEN** contact retrieval fails
- **THEN** the table SHALL display a failure message and offer a retry through the table's failure presentation.
- **AND** retry SHALL repeat contactsTable.load.

#### Scenario: contactsTable.name.properties

- **WHEN** the name column is rendered
- **THEN** it SHALL have:
  - displayName: Name
  - value: row.firstName + " " + row.lastName
  - sortable: false

#### Scenario: contactsTable.email.properties

- **WHEN** the email column is rendered
- **THEN** it SHALL have:
  - displayName: E-mail
  - binding: row.email
  - sortable: false

#### Scenario: contactsTable.actions.properties

- **WHEN** the actions column is rendered
- **THEN** it SHALL have:
  - displayName: Actions
  - elements: [editContact]
  - sortable: false

#### Scenario: contactsTable.editContact.properties

- **WHEN** editContact is rendered for a row
- **THEN** it SHALL have:
  - displayName: Edit
  - style: secondary
  - enabled: true

#### Scenario: contactsTable.editContact.click

- **WHEN** editContact is activated for a row
- **THEN** the system SHALL navigate to `/contact/{contactId}/edit` with:
  - contactId: row.contactId

### Requirement: /contact/{contactId}/edit

The system SHALL provide a form for editing an existing contact. It SHALL preserve the contact identifier and slug and persist changes only when the user saves.

```wiremd
# formTitle

[firstName________] [lastName________]
[email______________________________]
[phone______________________________]
[address____________________________]
[slug_______________________________]

---
[cancel] [save]
```

#### Scenario: buildingBlock.properties

- **WHEN** the building block is rendered
- **THEN** it SHALL have:
  - type: form

#### Scenario: buildingBlock.state

- **WHEN** the building block is entered
- **THEN** it SHALL own an original contact snapshot and an editable draft initialized by route.load.
- **AND** the draft SHALL contain firstName, lastName, email, phone and address; slug SHALL be displayed from the original snapshot.
- **AND** state SHALL remain local until save succeeds or cancel discards it.

#### Scenario: route.properties

- **WHEN** the route is resolved
- **THEN** it SHALL have:
  - pathParameters:
    - contactId: string, required, nonempty
  - queryParameters: none

#### Scenario: route.load

- **WHEN** the building block is accessed or initial retrieval is retried
- **THEN** the system SHALL retrieve the contact using:
  - operation: GET /contact/{contactId}
  - pathParameters:
    - contactId: route.path.contactId
- **AND** initialize the original snapshot and draft from the response, mapping null optional fields to empty inputs.

#### Scenario: route.loading

- **WHEN** the contact is being retrieved
- **THEN** the form SHALL display a loading indication and disable editing and saving.

#### Scenario: route.failure

- **WHEN** contact retrieval fails
- **THEN** if the response status is 404, the form SHALL display "Contact not found", disable editing and saving, and allow cancel to return to the list.
- **AND** for other failures, the form SHALL display a failure message and offer retry of route.load without enabling editing or saving.

#### Scenario: formTitle.properties

- **WHEN** formTitle is rendered
- **THEN** it SHALL have:
  - displayName: Edit contact
  - style: heading-1
  - visible: true

#### Scenario: firstName.properties

- **WHEN** firstName is rendered
- **THEN** it SHALL have:
  - displayName: First name
  - dataType: string
  - binding: draft.firstName
  - required: true
  - readonly: false
  - visible: true
  - style: default

#### Scenario: firstName.validate

- **WHEN** firstName is changed or the form is submitted
- **THEN** The trimmed value SHALL NOT be empty.
- **AND** invalid values SHALL receive field-specific feedback and prevent saving.

#### Scenario: lastName.properties

- **WHEN** lastName is rendered
- **THEN** it SHALL have:
  - displayName: Last name
  - dataType: string
  - binding: draft.lastName
  - required: true
  - readonly: false
  - visible: true
  - style: default

#### Scenario: lastName.validate

- **WHEN** lastName is changed or the form is submitted
- **THEN** The trimmed value SHALL NOT be empty.
- **AND** invalid values SHALL receive field-specific feedback and prevent saving.

#### Scenario: email.properties

- **WHEN** email is rendered
- **THEN** it SHALL have:
  - displayName: E-mail
  - dataType: email
  - binding: draft.email
  - required: true
  - readonly: false
  - visible: true
  - style: default

#### Scenario: email.validate

- **WHEN** email is changed or the form is submitted
- **THEN** The trimmed value SHALL be nonempty and a valid e-mail address.
- **AND** invalid values SHALL receive field-specific feedback and prevent saving.

#### Scenario: phone.properties

- **WHEN** phone is rendered
- **THEN** it SHALL have:
  - displayName: Phone
  - dataType: string
  - binding: draft.phone
  - required: false
  - readonly: false
  - visible: true
  - style: default

#### Scenario: phone.validate

- **WHEN** phone is changed or the form is submitted
- **THEN** An empty value SHALL be accepted; nonempty values SHALL satisfy the authoritative contract.
- **AND** invalid values SHALL receive field-specific feedback and prevent saving.

#### Scenario: address.properties

- **WHEN** address is rendered
- **THEN** it SHALL have:
  - displayName: Address
  - dataType: string
  - binding: draft.address
  - required: false
  - readonly: false
  - visible: true
  - style: default

#### Scenario: address.validate

- **WHEN** address is changed or the form is submitted
- **THEN** An empty value SHALL be accepted; nonempty values SHALL satisfy the authoritative contract.
- **AND** invalid values SHALL receive field-specific feedback and prevent saving.

#### Scenario: slug.properties

- **WHEN** slug is rendered
- **THEN** it SHALL have:
  - displayName: Slug
  - dataType: string
  - binding: original.slug
  - readonly: true
  - visible: true
  - style: default

#### Scenario: slug.dependency

- **WHEN** firstName or lastName changes
- **THEN** slug SHALL remain unchanged.

#### Scenario: cancel.properties

- **WHEN** cancel is rendered
- **THEN** it SHALL have:
  - displayName: Cancel
  - style: secondary
  - enabled: true

#### Scenario: cancel.dependency

- **WHEN** a save request is pending
- **THEN** cancel SHALL be disabled.
- **AND** otherwise cancel SHALL be enabled.

#### Scenario: cancel.click

- **WHEN** cancel is activated while enabled
- **THEN** the system SHALL discard unsaved changes and navigate to `/contact` without issuing a persistence request.

#### Scenario: save.properties

- **WHEN** save is rendered
- **THEN** it SHALL have:
  - displayName: Save
  - style: primary
  - enabled: false

#### Scenario: save.dependency

- **WHEN** the form state changes
- **THEN** save SHALL be enabled only if the contact has loaded, all editable fields are valid, the normalized draft differs from the original editable values, and no save request is pending.
- **AND** otherwise save SHALL be disabled.

#### Scenario: save.click

- **WHEN** save is activated while enabled
- **THEN** the system SHALL validate the complete draft and persist it using:
  - operation: PATCH /contact/{contactId}
  - pathParameters:
    - contactId: route.path.contactId
  - requestBody:
    - firstName: trimmed draft.firstName
    - lastName: trimmed draft.lastName
    - email: trimmed draft.email
    - phone: trimmed draft.phone, or null if empty
    - address: trimmed draft.address, or null if empty
- **AND** contactId and slug SHALL NOT be included in the request body.

#### Scenario: save.loading

- **WHEN** persistence is pending
- **THEN** the system SHALL display a saving indication and disable editing, save and cancel to prevent duplicate submissions or changes to the submitted draft.

#### Scenario: save.success

- **WHEN** persistence succeeds
- **THEN** the system SHALL discard the draft and navigate to `/contact`.
- **AND** the list SHALL retrieve current data according to contactsTable.load.

#### Scenario: save.failure

- **WHEN** persistence fails
- **THEN** the system SHALL remain on the form, preserve the draft, display failure feedback and map field-specific validation failures where the contract permits.
- **AND** editing SHALL be restored and save enablement SHALL be evaluated again according to save.dependency.
- **AND** the user SHALL be able to correct values or retry when valid.

## Validation notes

This example follows the supplied concept: property, dependency, interaction, behavior and collection scenarios. Column composition belongs to table properties. The example uses dependency for enablement and visibility, validate for validation, load for remote retrieval, and failure for unsuccessful operations including missing resources. The table identifier and row action notation are illustrative WireMD conventions, not parser-validated syntax. Retry is part of the failure presentation rather than a separately identified layout element. No authoritative OpenAPI document was supplied, and no OpenSpec or WireMD parser validation was performed. The contract assumptions above must be resolved before implementation.
