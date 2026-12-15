# CogniNote (frontend only)

A Create React App front end for a notes app with a file-upload button. The FastAPI backend it calls is not in this repository.

## What is in here

- `frontend/src/App.tsx` - the whole app: a note list, an add-note field, and a file input, talking to `http://127.0.0.1:8000` (overridable with `REACT_APP_API_BASE_URL`).
- `frontend/src/App.test.tsx` - the generated Create React App test.
- `frontend/` - a standard CRA project with Material UI (`@mui/material`), `react-scripts` and TypeScript.

## What it does

Loads notes from the API, adds a note, and uploads a file to it. All state lives in the component; the data comes from the backend at the URL above.

## What it is not

- Not fullstack in this repository: there is no backend code here, so on its own it loads nothing. The earlier README described "automated image OCR pipelines, vector semantic search and document tagging"; none of that code is in this repository.
- No deployment and no demo URL.

## Running it

`cd frontend && npm install && npm start`, with a compatible API on port 8000.
