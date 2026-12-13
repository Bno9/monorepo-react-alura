# Repository Guidelines

## Project Structure & Module Organization

This repository is a pnpm workspace with two independent apps:

- `apps/web/` contains the React + TypeScript interface, Vite configuration, HTML entry point, and source files in `src/` (`App.tsx`, `main.tsx`, `style.css`).
- `apps/python/` contains the Python app entry point (`main.py`) and its project metadata (`pyproject.toml`).
- Root `package.json` holds workspace-level shortcuts; `pnpm-workspace.yaml` defines workspace membership.

Keep app-specific code and dependencies inside that app. There are currently no test or shared-assets directories.

## Build, Test, and Development Commands

Run commands from the repository root:

- `pnpm install` installs workspace dependencies.
- `pnpm web:dev` starts the Vite development server.
- `pnpm web:build` creates the production bundle; `pnpm web:preview` serves it locally.
- `pnpm web <command>` forwards a pnpm command to `apps/web` (for example, `pnpm web add <package>`).
- `pnpm python` runs `apps/python/main.py` with Python 3.

No test runner or lint/format command is configured yet. If adding one, document its command here and keep tests beside the relevant app (for example, `apps/web/src/App.test.tsx`).

## Coding Style & Naming Conventions

Use two spaces for JavaScript, TypeScript, TSX, and CSS indentation; use four spaces for Python. Use `PascalCase` for React component files and names, `camelCase` for TypeScript variables and functions, and `snake_case` for Python functions and variables. Keep components in `apps/web/src/` and use descriptive filenames. TypeScript strict mode is enabled. No formatter or linter is currently configured.

## Frontend Architecture

Build UI styles with `styled-components`; avoid adding a separate styling system for new components. Organize reusable UI with Atomic Design: place small, reusable primitives in `atoms`, composed controls in `molecules`, and larger sections in `organisms`. Assemble page-level layouts from these pieces, keeping components focused and reusable. Put this structure under `apps/web/src/` as the frontend grows.

## Backend API Design

Design backend endpoints around resources, using plural nouns in URLs (for example, `/users`) and HTTP methods for actions (`GET`, `POST`, `PUT`/`PATCH`, `DELETE`). Return appropriate HTTP status codes and consistent JSON representations, including clear error responses. Keep requests stateless: each request must carry the context needed to process it. Respect method semantics and idempotency, avoid encoding actions in URLs, and validate inputs at the API boundary. Keep resource and business logic separate from transport handling where practical.

## Testing Guidelines

There is no established testing framework or coverage requirement. For changes that add behavior, include focused tests if a suitable test runner has been introduced; otherwise, describe the manual checks performed in the pull request.

## Commit & Pull Request Guidelines

Git history is unavailable in this checkout, so no repository-specific commit convention could be confirmed. Use short, imperative commit subjects (for example, `Add Python app shortcut`). Pull requests should explain the change, list relevant commands/checks, link related issues when applicable, and include screenshots for visible UI changes.

## Security & Configuration

Do not commit secrets, local environment files, generated `node_modules/`, or build output. Keep dependencies scoped to the app that uses them and update the pnpm lockfile when changing JavaScript dependencies.
