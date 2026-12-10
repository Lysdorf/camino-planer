# Camino Planner

An educational project built with Next.js and React for planning a Camino de Santiago pilgrimage. The project is a work in progress and will continue to evolve.

## Current features

- Choose from five routes: Camino Francés, Camino Portugués Coastal, Camino Inglés, Camino Primitivo, and Camino del Norte.
- Set a preferred daily distance and generate stages using route segments and intermediate stops.
- View stage distance and elevation gain and loss, and track completed stages and route progress.
- Estimate a trip budget based on accommodation, food, daily extras, and a reserve.
- Use a packing checklist with item status, estimated weight and cost, and custom items.
- Save the selected route, progress, budget settings, and packing list in the browser's local storage.

Data is stored in the current browser. The project does not have user accounts or cross-device synchronization.

## Technology stack

- **Next.js 16** — App Router and application framework
- **React 19** — user interface
- **JavaScript (ES modules)** — application logic
- **CSS Modules** — component styling
- **Web Storage API (`localStorage`)** — browser-side persistence
- **Node.js and npm** — runtime and package management
- **ESLint 9** — code linting
- **Node.js built-in test runner** — planner tests

## Run locally

Install Node.js and npm, then run:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available commands

```bash
npm run build        # Build the application
npm run start        # Start the production build
npm run lint         # Run ESLint
npm run test:planner # Run route planner tests
```

## Data and limitations

Distances and stages depend on the route data included in the project. The daily stage planner is experimental, and route and budget calculations are estimates. Check current routes, accommodation availability, and trail conditions with up-to-date sources before travelling.

## Project status

This project is not finished. Future work will continue to improve route data, the planning algorithm, and the user interface. Feedback and suggestions are welcome.
