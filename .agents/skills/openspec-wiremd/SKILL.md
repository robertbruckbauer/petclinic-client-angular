---
name: openspec-wiremd
description: Create and maintain route-based requirements using WireMD, covering screens, forms, tables, navigation, validation, drafts and transactional workflows independently with Angular. Persistence is handled via REST endpoints defined by an OpenAPI contract. Use for prompts like "Specify the screen for ..." or "Specify the form for ..." or "Specify the table for ..." or "Specify the workflow for ...".
---

## Task preconditions

You MUST NOT generate a spec change if even one of the preconditions is not met.

### Identify the target capability

A capability is the unique name of a collection of functionally related building blocks.
Its name always starts with `client-ui-` to distinguish it from technical requirements.
Extract exactly one target capability from the request.
If it is missing or ambiguous, request clarification and report the blocker.
Replace placeholder `{capability}` with the capability name.

### Identify the OpenAPI contract

Locate authoritative OpenAPI contracts before proceeding.
If none specified, request clarification and report the blocker.

### Identify the building blocks

Extract building blocks from the request.
Read [README.md](README.md) completely before the first step: it defines the vocabulary, route rules, element types, scenario types and coverage used below.
[EXAMPLE.md](EXAMPLE.md) illustrates a table and a form for one capability.

## Task steps

### Survey the existing specs

Read `openspec/specs/{capability}/spec.md`, the routes declared in all other specs and the domain specs that own the business rules involved.
Create `openspec/specs/{capability}/spec.md` otherwise.

Done when `openspec/specs/{capability}/spec.md` exists.

### Bind to the contract

For each building block, list every remote operation, and find its operation in the OpenAPI contract.
Read the parameters, request and response fields, status codes, errors and security of each operation.

Done when every remote operation has either a verified operation or a reported gap. A gap is anything the user needs that the contract does not provide or leaves unclear.

### Create or update the layout

Name the requirement `#### Requirement: {route}`
Write the single `wiremd` block of the requirement.
It is the inventory for the scenarios.

Done when every element the user requests has a stable identifier in the block.

### Create or update the scenarios

Name each scenario `#### Scenario: {owner}.{scenarioType}`.
Work through the owners:

1. `buildingBlock`: type, and state for drafts.
2. `route`: parameters, then loading of existing data and its failures, including a missing resource.
3. Elements in layout order: properties first, then validation, dependencies and interactions.

Done when every owner has its required scenarios and each behavior the request mentions appears in one of them.

### Create or update the navigation

Define all navigation into and out of a building block. 
Specify the target route for each navigation.

Done when each route is reachable or declared as a target.

## Validation checklist

- [ ] The capability name starts with `client-ui-`.
- [ ] Each route is unique across all specs and names exactly one requirement with one type and one `wiremd` block.
- [ ] Each element in a layout has exactly one properties scenario and the scenarios README.md requires for its type.
- [ ] Each scenario name is unique within its requirement, and its owner is `buildingBlock`, `route` or an element in the layout.
- [ ] Each remote operation matches the OpenAPI contract in method, path, parameters and fields, or is reported as a gap.
- [ ] Requirements are framework-independent: no Angular, component, template or CSS terms.

## Task output

Report a traceability matrix for each route with its associated REST endpoints.
Report unresolved gaps and blockers.
