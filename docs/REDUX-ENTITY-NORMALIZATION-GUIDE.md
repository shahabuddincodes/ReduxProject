# Redux Entity Normalization Guide

Normalization is a way to store related records so each entity has one clear source of truth.

## Why normalize state?
- Avoid storing duplicate copies of the same record.
- Make updates predictable when one entity appears in multiple views.
- Make it easier to look up a record by its ID.

## A common structure
- Store records in an object keyed by ID.
- Keep an array of IDs to represent ordering.
- Store relationships using IDs rather than deeply nested duplicate objects.

## Working with normalized data
- Select an entity by its ID when rendering a detail view.
- Update the entity in one place when its data changes.
- Keep ordering and filtering logic separate from the entity records.

## Redux Toolkit
- createEntityAdapter can provide common CRUD reducers and selectors.
- Define a stable ID strategy for your records.
- Use adapter selectors to read all records, one record, or IDs.

## Review checklist
- Is each entity stored only once?
- Are relationships represented clearly?
- Do selectors handle missing IDs?
- Are add, update, and remove operations tested?
