# Redux Component Testing Checklist

Use this checklist when testing React components that read from or dispatch Redux state.

## Store setup
- Create a fresh test store for each test when practical.
- Register the same reducers that the component needs.
- Avoid sharing mutable store state between unrelated tests.

## Rendering
- Render the component inside a Redux Provider.
- Pass the test store to the Provider.
- Keep test data small and focused on the behavior being checked.

## Verify user-visible behavior
- Check that the initial state is displayed correctly.
- Trigger the relevant user interaction.
- Confirm the expected updated value or message appears.
- Prefer assertions about what the user sees over assertions about internal implementation details.

## Async behavior
- Test loading feedback while a request is pending when that state is part of the UI.
- Test the successful result.
- Test the rejected request and its error feedback.
- Ensure tests wait for asynchronous UI updates.

## Test quality
- Give each test one clear purpose.
- Use descriptive test names.
- Cover important empty, invalid, and boundary cases.
- Clean up mocks and reset test data between tests.

## Final review
- Run the relevant test file first, then the full test suite.
- Investigate flaky tests rather than adding arbitrary delays.
- Keep tests aligned with the component's actual responsibilities.
