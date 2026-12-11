# ImpactLens

**Software Dependency & Change Impact Analyzer**

ImpactLens helps developers map software components and see what a change could affect. It visualizes manually recorded dependencies, traces how impact can propagate through them, and identifies circular dependency groups.

## Features and functionality

- **Manage an architecture.** Create projects and register services, databases, caches, and other components with a type and criticality. Add directed dependencies between components in the same project. When you delete a component, its incoming and outgoing dependencies are removed with it.
- **Explore the graph.** Select a component on the map or in the analysis picker. Pan, zoom, drag nodes, fit the map to the screen, or restore the automatic layout.
- **Analyze potential impact.** Review direct and indirect dependents, affected critical components, and the percentage of other components potentially affected. Choose a dependent to see one representative shortest propagation path. An arrow from A to B means A depends on B, so impact from a change to B can travel back to A.
- **Inspect circular dependencies.** View groups of mutually dependent components and focus a group to highlight its members and internal edges.

Reports describe potential structural impact. Confirming a runtime failure requires separate evidence. The app is a local, single-user MVP without authentication. Each project supports up to 200 components and 2,000 dependencies.

## Technologies used

| Area | Technologies |
| --- | --- |
| Frontend | JavaScript, React, Vite, Tailwind CSS, React Router, Axios, React Flow, Dagre, Lucide React |
| Backend and storage | Node.js, Express, Zod, Mongoose, MongoDB |
| Testing | Vitest, Supertest, Node.js test runner, Playwright Core with Microsoft Edge |

## Application architecture

```mermaid
flowchart LR
    UI["React workspace"] -->|"JSON via Axios"| API["Express API"]
    API --> Services["Validation and project services"]
    Services --> Graph["Impact and cycle analysis"]
    Services --> Models["Mongoose models"]
    Models --> DB[("MongoDB")]
```

The React workspace handles editing and visualization. The server validates requests and calculates impact and cycles from the saved relationships. MongoDB stores each project and its graph in one document, so the server can read the graph together and enforce relationship rules in atomic updates. The client checks graph revisions before displaying analysis. Separate requests have no shared transaction, and the project can change after a read.

## Setup and installation

Use Git, Node.js **22.12 or later**, npm, and a running MongoDB instance. A fresh checkout was verified with Node.js **22.14.0** and npm **10.9.2**.

```sh
git clone https://github.com/RishiKumarT/ImpactLens.git
cd ImpactLens
npm --prefix server ci
npm --prefix client ci
```

Create the environment files from their templates. These commands preserve existing settings.

**Windows PowerShell**

```powershell
if (-not (Test-Path -LiteralPath 'server/.env')) {
    Copy-Item -LiteralPath 'server/.env.example' -Destination 'server/.env'
}
if (-not (Test-Path -LiteralPath 'client/.env')) {
    Copy-Item -LiteralPath 'client/.env.example' -Destination 'client/.env'
}
```

**macOS or Linux**

```sh
if [ ! -e server/.env ] && [ ! -L server/.env ]; then
    cp server/.env.example server/.env
fi
if [ ! -e client/.env ] && [ ! -L client/.env ]; then
    cp client/.env.example client/.env
fi
```

The templates use MongoDB at `mongodb://127.0.0.1:27017/impactlens`, the API at `http://127.0.0.1:3000`, and the client at `http://127.0.0.1:5173`. Set `MONGODB_URI` in `server/.env` for a different database. If you change ports, keep `PORT`, `CLIENT_ORIGIN`, and `VITE_API_URL` consistent.

## Run the application

Optionally load **Commerce Platform — Demo** and **Service Mesh — Demo** with `npm --prefix server run seed`. Repeat runs skip recognized demo projects and preserve edits.

From the repository root, start the backend and frontend in separate terminals.

```sh
npm --prefix server run dev
```

```sh
npm --prefix client run dev
```

Open [ImpactLens](http://127.0.0.1:5173). Check [API health](http://127.0.0.1:3000/api/health) for MongoDB connectivity. In Commerce Platform, select **PostgreSQL** to see six impacted components and a **54.55%** blast radius. In Service Mesh, focus either of the two cycle groups.

**Verified results.** The final run passed **127 server tests and 40 client tests** with zero failures or skips. The Edge regression and production build also passed. Use `npm --prefix server test`, `npm --prefix client test`, and `npm --prefix client run build` to repeat those checks. For the browser regression, start both services with seeded demos and run `npm --prefix client run test:browser` with Edge installed.

## Screenshots

![Commerce Platform architecture explorer showing 12 components and their directed dependencies](assets/screenshots/architecture-explorer.png)

*Architecture explorer with automatic layout.*

![PostgreSQL change impact showing direct and indirect dependents and a 54.55% blast radius](assets/screenshots/change-impact-analysis.png)

*PostgreSQL impact and affected components.*

![Service Mesh showing two cyclic dependency groups and highlighted reciprocal edges](assets/screenshots/circular-dependencies.png)

*Service Mesh with the reciprocal dependency group in focus.*

## AI development experience using Code0

Code0 was used through its VS Code extension during design, integration, and testing. Here are three activities and their verification outcomes.

- **C0-01 — MongoDB database architecture and design.** Code0 compared embedded project graphs with separate collections and recommended an embedded graph with atomic relationship checks. The design was approved after reviewing MongoDB’s documented constraints. Later tests on a disposable database verified guarded writes.
- **C0-04 — Full-stack graph integration and debugging.** Code0 passed 12 client tests, checked live impact data, and reproduced invalid impact and cycle responses. Its server run was blocked. The fixes added response validation and paused analysis during refresh. Later server, client, and browser checks verified the fixes.
- **C0-05 — Testing and edge-case review.** Code0 passed 39 client tests, checked live API responses, and exercised a maximum-size graph and write-conflict handling. It also found a client validation gap for merged cycle groups. The follow-up added regression coverage, including exact cycle-group checks at the backend.
