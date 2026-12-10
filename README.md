# Redux Project

A React application for practising **Redux state management** and modern frontend development. The project uses Redux Toolkit to organise application state and connects the store to React components through React Redux.

## Tech Stack

- React 19 and React DOM
- Redux Toolkit and React Redux
- React Router DOM for client-side navigation
- Axios for HTTP requests
- Bootstrap and React Bootstrap for UI styling
- React Toastify for toast notifications
- Vite for development and production builds
- ESLint for code-quality checks

## Getting Started

### Prerequisites

Install Node.js and npm. Verify the installation:

```bash
node --version
npm --version
```

### Clone the repository

```bash
git clone https://github.com/shahabuddincodes/ReduxProject.git
cd ReduxProject
```

### Install dependencies

```bash
npm install
```

### Run the development server

```bash
npm run dev
```

Vite displays the local development URL in your terminal.

## Available Scripts

- `npm run dev` — start the Vite development server.
- `npm run build` — create the production build.
- `npm run preview` — preview the production build locally.
- `npm run lint` — run ESLint checks.

## Learning Focus

This repository is useful for practising:

- Creating and configuring a Redux Toolkit store.
- Connecting React components to a central store.
- Managing state with slices and actions.
- Organising UI code into reusable components.
- Working with API requests and frontend dependencies.

The exact features and current implementation should be verified in the source code before extending the application.

## Development Workflow

1. Create a focused feature branch.
2. Make a small, testable change.
3. Run `npm run lint` and `npm run build`.
4. Review the changes before committing.
5. Use a clear commit message describing the change.

## Author

**Shahab Uddin** — [GitHub profile](https://github.com/shahabuddincodes).

## State Management Practice

When adding a state feature, keep related state and reducers together in a slice. Use selectors to read state and dispatch actions from event handlers. Avoid duplicating values in local component state when they are already managed globally.

For asynchronous work, keep request, success, and failure states explicit. Handle rejected requests in the UI and avoid exposing private API credentials in browser code.

## Suggested Next Steps

- Add focused tests for reducers and important UI flows.
- Document the purpose of each slice as the application grows.
- Add accessible labels and keyboard-friendly interactions.
- Review loading, empty, and error states for API-driven screens.

