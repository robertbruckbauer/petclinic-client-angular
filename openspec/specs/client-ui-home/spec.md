# client-ui-home Specification

## Purpose

Defines the home page of the Angular client.

## Requirements

### Requirement: /

The system SHALL provide a home page at the root route that welcomes the user and shows the current application version.

```wiremd
# pageTitle

welcomeText

((versionBadge))
```

#### Scenario: buildingBlock.properties

- **WHEN** the building block is accessed
- **THEN** the building block SHALL have:
  - type: form
- **AND** it SHALL be read-only

#### Scenario: route.properties

- **WHEN** the root URL of the application is opened
- **THEN** the building block is rendered
- **AND** the route SHALL have:
  - pathParameters: none
  - queryParameters: none

#### Scenario: route.load

- **WHEN** the building block is accessed
- **THEN** the system SHALL retrieve the version from the static `VERSION` file served with the application
- **AND** the retrieval SHALL NOT use a REST operation

#### Scenario: route.failure

- **WHEN** the version cannot be loaded
- **THEN** the building block SHALL still be rendered

#### Scenario: pageTitle.properties

- **WHEN** the building block is rendered
- **THEN** pageTitle SHALL have:
  - displayName: "Petclinic"
  - visible: true

#### Scenario: welcomeText.properties

- **WHEN** the building block is rendered
- **THEN** welcomeText SHALL have:
  - displayName: "Welcome to the Petclinic."
  - visible: true

#### Scenario: versionBadge.properties

- **WHEN** the building block is rendered
- **THEN** versionBadge SHALL have:
  - displayName: "Version {version}"
  - binding: the content of the `VERSION` file without surrounding whitespace
  - emptyDisplay: "Version —"
  - visible: true
  - style: primary

#### Scenario: versionBadge.dependency

- **GIVEN** the `VERSION` file exists
- **WHEN** the building block is rendered
- **THEN** versionBadge SHALL display the content of the `VERSION` file
