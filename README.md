# HR Workflow Designer

A React + TypeScript prototype for the Tredence Full Stack Engineering Intern case study. It lets an HR admin compose internal workflows on a React Flow canvas, configure each node from a dynamic form panel, and run a mock sandbox simulation against the serialized graph.

## What is included

- Drag-and-drop React Flow canvas
- Custom workflow nodes for `Start`, `Task`, `Approval`, `Automated Step`, and `End`
- Right-side node configuration panel with type-specific controlled forms
- Mock API layer for:
  - `GET /automations`
  - `POST /simulate`
- Workflow sandbox panel with validation feedback and execution timeline
- Validation rules for start/end constraints, missing connections, cycles, and unreachable nodes
- Responsive layout with a polished dashboard-style UI

## Tech stack

- React
- TypeScript
- Vite
- React Flow (`@xyflow/react`)
- Lucide icons

## Project structure

```text
src/
  api/
    mockApi.ts
  components/
    NodeConfigPanel.tsx
    Sidebar.tsx
    SimulationPanel.tsx
    WorkflowNode.tsx
  lib/
    workflow.ts
  types/
    workflow.ts
  App.tsx
  index.css
  main.tsx
```

## How to run

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
```

## Architecture notes

- `src/types/workflow.ts` contains the core workflow and simulation types.
- `src/lib/workflow.ts` centralizes node factories, workflow serialization, validation, and shared node presentation helpers.
- `src/api/mockApi.ts` simulates asynchronous API calls and keeps API concerns separate from UI concerns.
- `src/App.tsx` owns the graph state and coordinates canvas behavior, selection, validation, and simulation.
- `src/components/NodeConfigPanel.tsx` renders dynamic, node-type-specific forms and supports extensibility for future node types.

## Key design decisions

- Used a single custom React Flow node component with typed config unions so the system stays easy to extend without duplicating render logic.
- Kept the mock API local and asynchronous instead of introducing a full mock server to keep the prototype lightweight and submission-friendly.
- Added live validation to show engineering thinking around graph constraints and sandbox safety.
- Started with a prebuilt onboarding flow so reviewers can interact with a working example immediately while still supporting drag-and-drop creation.

## Assumptions

- No authentication or backend persistence is needed.
- A lightweight local mock service satisfies the mock API requirement for this prototype.
- The workflow is treated as a directed acyclic graph for simulation.

## If I had more time

- Export and import workflow JSON
- Undo and redo history
- Better edge-level validation messages
- Richer simulation branching
- Persisted drafts and autosave
