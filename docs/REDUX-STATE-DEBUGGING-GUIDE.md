# Redux State Debugging Guide

This guide is a practical checklist for investigating unexpected Redux state in a React application.

## 1. Reproduce the issue
- Write down the action that triggers the problem.
- Record the expected state and the actual state.
- Reproduce the same steps consistently before changing code.

## 2. Inspect the action
- Confirm the correct action or thunk is dispatched.
- Check the action payload and its shape.
- Make sure the component is not dispatching the action more often than intended.

## 3. Inspect the reducer
- Confirm the action is handled by the expected slice.
- Check that the reducer updates the intended property.
- With Redux Toolkit, use the supported Immer draft pattern; do not return a conflicting replacement value after mutating the draft.

## 4. Inspect selectors and components
- Verify selectors read the correct state path.
- Check whether a component is using stale local state instead of the Redux value.
- Keep selectors focused and avoid unnecessary derived calculations in render logic.

## 5. Check asynchronous flows
- For createAsyncThunk, inspect pending, fulfilled, and rejected cases.
- Confirm loading and error state are reset at the right time.
- Handle rejected requests visibly rather than silently ignoring them.

## 6. Regression checks
- Add a test for the action or reducer that caused the issue.
- Test both the normal case and an edge case.
- Re-run the affected component or integration tests after the fix.

## Debugging rule
Change one thing at a time, verify the state transition, and document the root cause so the same issue is easier to diagnose later.
