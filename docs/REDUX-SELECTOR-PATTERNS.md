# Redux Selector Patterns

Selectors provide a focused way to read data from the Redux store.

## Keep selectors focused
- Select only the state needed by a component.
- Give selectors descriptive names that explain the data they return.
- Keep components from depending on unrelated parts of the store.

## Derived data
- Use a memoized selector when a calculation is expensive or creates a new array or object on every call.
- Keep simple property access selectors straightforward.
- Avoid duplicating derived values in the store when they can be calculated from existing state.

## Component usage
- Use useSelector to read store data.
- Keep the selected result as small and stable as practical.
- Dispatch actions for changes rather than modifying selected state directly.

## Review checklist
- Does the selector read the correct slice?
- Is the returned value stable where necessary?
- Is expensive filtering or sorting memoized?
- Are selector tests covering empty and populated state?
