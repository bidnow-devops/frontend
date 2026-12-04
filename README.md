# Coffee Corner — Frontend

The customer-facing web app for Coffee Corner. It shows the drinks menu and lets a customer place an order. It is a single-page app built with **React 19**, **TypeScript**, and **Vite 6**, and in Docker it is served by **Nginx**.

This document explains how the frontend works: in the code, locally, in Docker, and in the Git repository's CI/CD pipeline. Deployment is handled by the [`infra`](https://github.com/bidnow-devops/infra) repo.

## How the app works

```text
Browser
  |
  |  GET /            -> index.html + JS/CSS bundle (built by Vite)
  |  GET /api/menu    -> list of drinks
  |  POST /api/orders -> { "itemId": "espresso" }
  v
Nginx (web container, port 8080)
  |
  |  /api/*  is proxied to  http://api:3000/api/*
  v
NestJS API (api container, port 3000)
```

1. `index.html` loads `src/main.tsx`, which mounts the `<App />` component into `#root`.
2. On load, `MenuSection` (through the `useMenu` hook) calls `GET /api/menu` and renders one `DrinkCard` per drink. While waiting it shows "Brewing up the menu…"; if the request fails it shows an error with a **Try again** button, and an empty menu shows "The menu is empty right now."
3. Clicking **Order this** sends `POST /api/orders` with the drink's `itemId`. The API's message ("Order placed!" or an error) is shown above the menu. While an order is in flight, all order buttons are disabled.
4. The frontend always calls the API with a **relative path** (`/api/...`). It never needs to know the API's address: in development Vite forwards `/api` to the API, and in Docker Nginx does. On Kubernetes the load balancer sends `/api` straight to the backend.

## Project structure

```text
frontend/
├── index.html        # HTML entry point (page title, meta tags, #root)
├── Dockerfile        # Two-stage build: Vite bundle -> unprivileged Nginx on :8080
├── nginx.conf        # Nginx config used by the Docker image
├── package.json      # Scripts and dependencies
├── tsconfig.json     # Strict TypeScript settings
├── vite.config.ts    # React plugin + /api dev proxy to localhost:3000
└── src/
    ├── main.tsx      # Mounts <App /> in React StrictMode
    ├── App.tsx       # Page layout: Header, Hero, MenuSection, Footer
    ├── api.ts        # fetchMenu() and placeOrder(): all calls to the API
    ├── types.ts      # Shared types (Drink, Notice)
    ├── hooks/
    │   ├── useMenu.ts    # Loads the menu; loading/error state and reload()
    │   └── useOrder.ts   # Places an order; tracks in-flight order and notice
    ├── components/
    │   ├── Header.tsx
    │   ├── Hero.tsx
    │   ├── MenuSection.tsx  # Feedback messages, retry, empty state, grid
    │   ├── DrinkCard.tsx    # One drink: icon, number, price, order button
    │   └── Footer.tsx
    └── styles.css    # All styling
```

Rule of thumb: components only render, hooks hold state, and `api.ts` is the only file that calls `fetch`.

## Run it locally

Needs the [backend](https://github.com/bidnow-devops/backend) running on port 3000.

```bash
npm ci
npm run dev            # http://localhost:5173, /api is proxied to http://localhost:3000
```

| Command                      | What it does                                 |
| ---------------------------- | -------------------------------------------- |
| `npm run dev`                | Vite dev server                              |
| `npm run build`              | type-check (`tsc -b`) and build into `dist/` |
| `npm run lint`               | ESLint, including the React Hooks rules      |
| `npm run format:check`       | Prettier check (`npm run format` fixes)      |
| `docker build -t frontend .` | production image: Nginx, non-root, port 8080 |

## CI/CD (`.github/workflows/ci.yml`)

```text
pull request / push to main
  ├─ Secret scan   gitleaks over the full git history
  ├─ Validate      npm ci, lint, format check, npm audit, build
  └─ Image         docker build, Trivy: secrets in the image = fail, vulnerabilities = report
main only, after all three pass:
  ├─ push the image to ECR (app-frontend), tagged sha-<commit>
  ├─ infra: deploy-dev            -> fe-dev
  └─ infra: staging-release PR    -> staging after a human merges it, then prod via releases/prod.yaml
```

This repo never deploys anything itself: [`infra`](https://github.com/bidnow-devops/infra) does.
AWS access uses OIDC (no stored keys). The role `gha-ecr-push-frontend` trusts only `main` of this repo.

**Settings this repo needs** (Settings -> Secrets and variables -> Actions):

| Kind     | Name                       | Value                                      |
| -------- | -------------------------- | ------------------------------------------ |
| Variable | `AWS_ACCOUNT_ID`           | the AWS account id                         |
| Variable | `DISPATCH_APP_ID`          | App ID of the `bidnow-dispatch` GitHub App |
| Secret   | `DISPATCH_APP_PRIVATE_KEY` | that App's private key                     |

**Before your first commit:** `pre-commit install` (blocks commits that contain secrets).
