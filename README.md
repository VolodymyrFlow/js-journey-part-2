# Discipline Tracker — JavaScript Journey Part 2

A React task-management application demonstrating component-based forms, immutable state updates, and browser persistence. Tasks can be grouped by category and filtered by completion status.

## Tech Stack

React 19, JavaScript, Vite 8, CSS, localStorage.

## Features

- Add, edit, delete, and complete tasks.
- Assign Coding, Dance, Workout, or Life categories.
- Combine category and completion-status filters.
- View task totals, completion progress, and category counts.
- Clear all tasks or only completed tasks.
- Persist tasks and filter settings in the browser.

## Run Locally

Use Node.js 22.12+ and npm. Run from the repository root:

```bash
npm install
npm run dev
```

Open the address printed by Vite. No backend or API keys are required.

## Checks

```bash
npm run lint
npm run build
npm run preview
```

## Notes

This version does not include text search. Data is local to the browser, with no account system or remote database.
