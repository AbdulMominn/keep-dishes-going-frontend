# Keep Dishes Going — Frontend

A React and TypeScript application for restaurant management and customer ordering.

## Overview

Customers can browse restaurants, view menus, check out and track orders. Restaurant owners have views for managing dishes and reviewing orders.

## Technology stack

- React and TypeScript
- Vite
- Material UI
- TanStack Query and Axios
- Keycloak JavaScript adapter
- React Router

## Key features

- Restaurant and menu browsing
- Checkout and order tracking
- Restaurant owner dashboard
- Dish creation and editing
- Pending and active order views

## Architecture

Route-level pages compose reusable components. Services communicate with the backend, while the security context integrates Keycloak and route guards protect selected views.

## Local setup

### Prerequisites

- Node.js and npm
- A running Keep Dishes Going backend and Keycloak instance for integrated functionality

From the repository root

```bash
npm ci
```

Configure `VITE_BACKEND_URL`, `VITE_KC_URL`, `VITE_KC_REALM` and `VITE_KC_CLIENT_ID` for your local environment. Keep secrets out of `VITE_` variables because they can be included in the browser bundle.

## Run

```bash
npm run dev
```

Open the URL printed by Vite.

## Build and checks

```bash
npm run build
npm run lint
npm run preview
```

The build runs TypeScript checks and creates a production bundle. Preview serves the bundle locally.

## Project structure

```text
src/
  pages/       Route-level views
  components/  Reusable interface components
  context/     Security context
  services/    Backend requests
  hooks/       React hooks
  model/       TypeScript models
package.json   Dependencies and scripts
vite.config.ts Vite configuration
```
