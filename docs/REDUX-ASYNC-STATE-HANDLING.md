# Redux Async State Handling

Async requests introduce loading, success, and failure states into a React application.

## State shape
- Track whether a request is idle, loading, succeeded, or failed.
- Keep response data separate from the error message.
- Reset stale errors when a new request begins.

## UI behavior
- Show loading feedback while waiting for a response.
- Display useful empty states when successful results contain no data.
- Present a readable error and a retry path when appropriate.
- Prevent repeated actions when a request is already in progress.

## Redux Toolkit
- Handle pending, fulfilled, and rejected actions from createAsyncThunk.
- Store the fulfilled payload in the correct slice.
- Capture rejected request information without exposing sensitive server details.

## Quality checks
- Test initial state, successful response, empty response, and failure.
- Verify loading state is cleared after completion.
- Ensure a later successful request clears an earlier error.
