# Flow Editor — Full-Stack Interactive SVG Flowchart Builder

A library-free, interactive node-based flowchart and workflow studio built with **React, TypeScript, Tailwind CSS, native SVG, and a Node.js + Express TypeScript backend**. Designed to demonstrate custom coordinate geometry, horizontal and vertical cubic Bézier edge routing, mobile multi-touch gestures, real-time graph linting, conditional execution simulation, full-stack persistence, and deterministic unit + E2E testing without relying on third-party diagramming libraries.

<!-- Replace with your deployed Vercel URL -->
**[Live Demo]([https://flow-editor-ten.vercel.app](https://flow-editor-ten.vercel.app)/)**

![Flow Editor Demo](./docs/demo.gif)

---

## Features

- **Embeddable `<FlowEditor />` SDK (`src/components/FlowEditor.tsx`):** Prop-driven React component supporting controlled (`value` / `onChange`) and uncontrolled state, custom node type schemas, per-node JSON config payloads, `readOnly` mode, feature toggles, and an imperative ref handle (`fitView`, `autoLayout`, `exportPng`, `exportSvg`).
- **Infinite Pan, Cursor-Centred Zoom & Mobile Pinch-to-Zoom:** Smooth canvas panning, wheel-zooming anchored to the cursor position via a native non-passive `wheel` listener, and two-finger pinch-to-zoom + pan support for touchscreens.
- **4-Port Horizontal & Vertical Wiring:** Every node supports **Left/Top input ports** and **Right/Bottom output ports**, enabling both left-to-right and top-to-bottom flowcharts with live dashed Bézier preview curves and a `24px` magnetic snap radius.
- **Mobile-First Touch Support:** Supports both **tap-to-connect** (tap an output port, then tap any input port) and **drag-to-connect** with `r={18}` invisible touch targets and `touch-action: none` so dragging never triggers browser page scrolling.
- **Node Properties & Conditional Edge Inspectors:** Configure node roles (`Trigger`, `Action`, `Condition`, `Output`, or custom domain schemas), accent colour swatches, step notes, JSON config payloads, and midpoint branch labels (`True`/`False`, `Success`/`Error`, or custom rules) with automatic `True`/`False` assignment when wiring from `Condition` nodes.
- **Interactive Execution Console & Conditional Simulation:** Step through workflows with **Play / Pause** or manual **Next Step** debugging, interactively pick branches when paused on `Condition` nodes, and inspect timestamped execution logs.
- **Real-Time Workflow Health Linter:** Live toolbar badge checking for missing triggers, incomplete `Condition` branches, unlabeled conditional paths, orphan nodes, dead ends, and cycles—with one-click viewport focusing to any flagged node or edge.
- **Templates Gallery & `Ctrl+K` Command Palette:** Load curated starter blueprints (*Webhook Auth & Validation*, *CI/CD Release Pipeline*, *AI Support Ticket Triage*) with miniature SVG previews, or press `Ctrl+K` (`Cmd+K`) to jump to any node or trigger editor actions via keyboard.
- **One-Click Topological Auto-Layout:** Organizes complex diagrams into clean left-to-right columns using longest-path DAG layering and barycenter row sorting.
- **Marquee Multi-Select, Group Drag & Subgraph Duplication:** Select multiple nodes with `Shift + Drag` or Select Mode, move groups together as one undoable step, and duplicate/copy/paste connected subgraphs (`Ctrl+D` / `Ctrl+C` / `Ctrl+V`) with internal wires and branch labels preserved.
- **Smart Alignment Guides & `24px` Grid Snap:** Dynamic magnetic alignment lines for node edges and centres (`6px` threshold) paired with an optional `24px` grid-snap toggle.
- **Interactive SVG Minimap:** Live miniature overview in the bottom-right corner with click-to-jump and drag-to-pan camera navigation.
- **Auto-Framed PNG (2x) & SVG Image Exports:** Export crisp, retina-resolution `.png` images or standalone `.svg` files centred around the diagram bounds regardless of current zoom or pan.
- **Full-Stack Persistence (`Saved Flows`) & Offline Auto-Save:** Name, save, reopen, and delete flowcharts via a **Node.js + Express + TypeScript** REST API, paired with automatic `localStorage` recovery and `.json` import/export with runtime schema validation.
- **Inline Node Renaming & Undo/Redo History:** Double-click any node to edit its label directly inside the SVG via `<foreignObject>` (`Enter` to save, `Escape` to cancel), backed by a full undo/redo history stack.

---

## Embedding the `<FlowEditor />` SDK

Import `<FlowEditor />` from `src/index.ts` (or directly from `src/components/FlowEditor.tsx`) to embed the workflow studio inside any sized container with controlled state, custom node schemas, feature toggles, or an imperative ref handle:

```tsx
import { useRef, useState } from 'react';
import {
  DEFAULT_NODE_TYPES,
  FlowEditor,
  type FlowEditorHandle,
  type GraphState,
} from './index';

export function WorkflowStudio({ initialGraph }: { initialGraph: GraphState }) {
  const editorRef = useRef<FlowEditorHandle null |>(null);
  const [graph, setGraph] = useState<GraphState>(initialGraph);

  return (
    <div className="h-[640px] w-full">
      <FlowEditor '#a855f7', 'AI 'gpt-4o', 'llm-agent', ...DEFAULT_NODE_TYPES, 0.2 Agent', ]} defaultColor: defaultData: features="{{" flowName="Customer Onboarding" healthLinter: label: minimap: model: nodeTypes="{[" onChange="{setGraph}" ref="{editorRef}" simulation: temperature: true, type: value="{graph}" { }, }}/>
    </div>
  );
}
```

---

## Architecture & Project Structure

All coordinate math, layout algorithms, validation rules, storage guards, and API clients are decoupled from React components so they remain pure and deterministically testable:

```text
flow-editor/
├── LICENSE.md                        # Commercial single-project & team licence terms
├── server/                           # Node.js + Express + TypeScript REST API
│   ├── src/
│   │   └── index.ts                  # CRUD endpoints (/api/flows) & JSON persistence
│   ├── package.json
│   └── tsconfig.json
├── scripts/
│   └── record-demo.mjs               # Automated Playwright walkthrough recorder for demo.gif
└── src/                              # React 19 + TypeScript + SVG Frontend
    ├── index.ts                      # Public SDK barrel exports (<FlowEditor/>, types & utils)
    ├── App.tsx                       # Host application shell wiring persistence & Saved Flows modal
    ├── types/graph.ts                # Serialisable Node, Edge, PortSide, SDK Props & Handle types
    ├── data/
    │   └── templates.ts              # Curated workflow blueprints & deep-clone helpers
    ├── utils/
    │   ├── geometry.ts               # screenToCanvas(), zoomTowardsPoint(), getBezierPath(), getBezierMidpoint(), getFitViewport()
    │   ├── graphValidation.ts        # canConnect() edge guards & lintWorkflowGraph() health checks
    │   ├── execution.ts              # Stateful topological & conditional branch simulation engine
    │   ├── autoLayout.ts             # Longest-path DAG layering & barycenter row sorting
    │   ├── alignment.ts              # Magnetic edge/centre alignment guides & 24px grid snapping
    │   ├── subgraph.ts               # Subgraph cloning with ID remapping & internal edge preservation
    │   ├── exportImage.ts            # Standalone SVG serialization & 2x Retina PNG rasterizer
    │   ├── storage.ts                # localStorage auto-save, JSON download & runtime type guards
    │   └── api.ts                    # Typed fetch client for the Express backend
    ├── hooks/
    │   └── useHistory.ts             # Generic undo/redo stack with silent 60fps drag updates
    ├── components/
    │   ├── FlowEditor.tsx            # Prop-driven embeddable SDK component & imperative refhandle
    │   ├── Canvas.tsx                # Pure SVG renderer, pinch-to-zoom, marquee select, guides & 4-port wiring
    │   ├── NodeInspectorPanel.tsx    # Side/bottom drawer for node type, accent colour, notes & JSON payload
    │   ├── EdgeInspectorPanel.tsx    # Side/bottom drawer for conditional branch labels & presets
    │   ├── ExecutionConsole.tsx      # Step-by-step playback bar, branch picker & trace log
    │   ├── WorkflowHealthPopover.tsx # Real-time graph linter badge & clickable issue navigator
    │   ├── Minimap.tsx               # Interactive miniature overview & viewport navigator
    │   ├── TemplatesModal.tsx        # Filterable workflow templates gallery with SVG previews
    │   ├── CommandPalette.tsx        # Ctrl+K fuzzy search for actions, canvas nodes & templates
    │   └── SavedFlowsModal.tsx       # Modal UI to save, open, and delete server-persisted diagrams
    └── tests/
        ├── geometry.test.ts          # Vitest unit tests for coordinate math & Bézier paths
        ├── graphValidation.test.ts   # Vitest unit tests for edge guards & workflow health linter
        ├── autoLayout.test.ts        # Vitest unit tests for topological DAG auto-layout
        ├── alignment.test.ts         # Vitest unit tests for magnetic guides & 24px grid snap
        ├── subgraph.test.ts          # Vitest unit tests for multi-node subgraph duplication
        ├── execution.test.ts         # Vitest unit tests for conditional branch simulation
        ├── templates.test.ts         # Vitest unit tests validating all starter templates
        ├── sdk.test.ts               # Vitest unit tests for custom node schemas & JSON payloads
        └── editor.spec.ts            # Playwright E2E tests for drag geometry, wiring & undo
```

---

## Backend REST API Endpoints

The Express TypeScript service (`server/src/index.ts`) exposes the following endpoints:

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Health-check status and available endpoints |
| `GET` | `/api/flows` | List metadata summaries (`id`, `name`, `updatedAt`, node/edge counts) for all saved flowcharts |
| `GET` | `/api/flows/:id` | Retrieve full `nodes` and `edges` payload for a saved flowchart |
| `POST` | `/api/flows` | Create a new saved flowchart or update an existing one by `id` |
| `DELETE` | `/api/flows/:id` | Permanently delete a saved flowchart by `id` |

---

## Keyboard Shortcuts & Gestures

| Action | Shortcut / Gesture |
| --- | --- |
| Open / close Command Palette | `Ctrl + K` / `Cmd + K` |
| Marquee multi-select nodes | `Shift + Drag` (or toggle **Select** mode) |
| Toggle node in multi-selection | `Shift + Click` |
| Select all nodes | `Ctrl + A` / `Cmd + A` |
| Duplicate selected nodes & internal edges | `Ctrl + D` / `Cmd + D` |
| Copy / paste selected subgraph | `Ctrl + C` / `Ctrl + V` |
| Undo | `Ctrl + Z` / `Cmd + Z` |
| Redo | `Ctrl + Shift + Z` or `Ctrl + Y` |
| Delete selected node(s) / edge | `Delete` or `Backspace` |
| Clear selection / close modal | `Escape` |
| Save / cancel inline rename | `Enter` / `Escape` (after double-clicking node) |
| Zoom centred on cursor / fingers | `Scroll Wheel` or `Two-Finger Pinch` |

---

## Local Setup (Frontend + Backend)

### 1. Clone and install dependencies
```bash
git clone [https://github.com/vishnupvstar1-create/flow-editor.git](https://github.com/vishnupvstar1-create/flow-editor.git)
cd flow-editor
npm install
npm --prefix server install
```

### 2. Run both servers in separate terminals
- **Terminal 1 — Start the TypeScript API (`http://localhost:4000`):**
  ```bash
  npm --prefix server run dev
  ```
- **Terminal 2 — Start the Vite Frontend (`http://localhost:5173`):**
  ```bash
  npm run dev
  ```

---

## Deployment

- **Backend (Render Web Service):**
  - **Root Directory:** `server`
  - **Branch:** `master`
  - **Build Command:** `npm install && npm run build`
  - **Start Command:** `npm start`
- **Frontend (Vercel):**
  - Set environment variable `VITE_API_URL` to your deployed Render service URL (e.g., `https://flow-editor-api.onrender.com`) and redeploy.

---

## Objective Verification & Tests

This project includes unit tests (Vitest) and browser E2E tests (Playwright) to verify geometry, layout, validation, simulation, and DOM/SVG state deterministically.

### 1. Run Unit Tests (Vitest)
```bash
npm test
```
Verifies:
- `screenToCanvas`, `zoomTowardsPoint`, `getBezierPath`, and `getBezierMidpoint` coordinate math across pan/zoom states.
- `canConnect` self-loop/duplicate guards and `lintWorkflowGraph` checks (incomplete conditions, orphan nodes, missing triggers, and cycles).
- `autoLayoutGraph` longest-path DAG layering and non-overlapping column arrangement.
- `computeSnappedGroupDrag` magnetic alignment guides and `24px` grid snapping.
- `duplicateSubgraph` multi-node cloning with remapped IDs and preserved branch labels.
- `createInitialSimulation` & `advanceSimulation` conditional branch selection and untaken-branch pruning.
- `FLOW_TEMPLATES` runtime schema validity and lint compliance.
- `DEFAULT_NODE_TYPES` and custom domain node schemas with structured JSON payloads.

### 2. Run E2E Tests (Playwright)
```bash
npx playwright install chromium
npm run test:e2e
```
Verifies in headless Chromium:
- Dragging `node-1` by `(+100px, +50px)` updates `edge-1`'s SVG `d` attribute to the exact expected cubic Bézier coordinates.
- Dragging a node's output port onto its own input port renders the dashed preview line, then rejects the self-loop on release.
- Selecting a node and pressing `Delete` removes both the node and its attached edge, and pressing `Ctrl+Z` restores both.

---

## Tech Stack

- **Frontend:** React 19, TypeScript (strict + `verbatimModuleSyntax`), Tailwind CSS v4, Lucide React, Native SVG
- **Backend:** Node.js, Express, TypeScript
- **Build & Testing:** Vite, Vitest, Playwright

---

## Licence

Commercial usage is governed by [`LICENSE.md`](./LICENSE.md) (Single-Project and Unlimited / Team tiers).
