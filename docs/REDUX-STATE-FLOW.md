# Redux State Flow

This note summarises the intended data flow when building features with Redux Toolkit and React Redux.

## Typical Flow

1. A user interacts with a React component.
2. The component dispatches an action.
3. A reducer in the relevant slice calculates the next state.
4. The Redux store holds the updated state.
5. Components that select the affected state render with the new values.

## Responsibilities

- **Store:** combines the application's state slices.
- **Slice:** groups a feature's initial state and reducer logic.
- **Action:** describes an event that should change state.
- **Selector:** reads a specific value from the store.
- **Component:** displays data and dispatches actions in response to user interaction.

## Practical Guidelines

- Keep each slice focused on one feature or domain.
- Use selectors rather than reaching into unrelated component internals.
- Avoid storing values globally when they are only needed by one component.
- Keep asynchronous request states explicit: idle, loading, succeeded, or failed.
- Do not put secrets or private credentials in frontend state.

## Review Questions

- Is this state shared by multiple components?
- Does the slice have a clear responsibility?
- Are actions named after meaningful events?
- Does the UI handle loading and failure states?
