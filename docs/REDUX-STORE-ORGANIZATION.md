# Redux Store Organization

A predictable store structure makes a React application easier to maintain.

## Organize by feature
- Keep each feature's reducer and related logic in its slice.
- Use clear feature names for slice files.
- Avoid placing unrelated application state in one large slice.

## Configure the store
- Combine feature reducers through configureStore.
- Keep middleware configuration explicit.
- Add new reducers in one consistent location.

## State design
- Store the minimum data needed by the application.
- Normalize relational or repeated data when it makes updates simpler.
- Keep temporary UI-only state local when it does not need to be shared.

## Maintenance
- Export actions and reducer from the slice module.
- Keep selectors close to the feature they describe.
- Test important state transitions independently.
- Review state shape when features change rather than adding duplicate fields.
