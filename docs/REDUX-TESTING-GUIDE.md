# Redux Testing Guide

## What to test

- Reducers: verify that an action produces the expected state.
- Selectors: verify that derived values are calculated correctly.
- Async thunks: cover loading, success, and failure states.
- Components: verify that users can see and interact with state-driven UI.

## Reducer test checklist

1. Start with a known initial state.
2. Dispatch a representative action.
3. Assert only the expected state fields changed.
4. Check edge cases such as an unknown action or missing item.
5. Avoid mutating the original state in test expectations.

## Async thunk scenarios

For each async operation, test:
- Pending: loading becomes true and previous errors are cleared.
- Fulfilled: returned data is stored and loading becomes false.
- Rejected: a useful error is stored and loading becomes false.

Keep tests focused on observable behavior rather than Redux implementation details.