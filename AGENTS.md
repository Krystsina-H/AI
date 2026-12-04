# Repository Guidelines

## Project Structure & Module Organization

This is a React 19, TypeScript, and Vite teaching project: a Russian-language task board backed by browser `localStorage`.

- `src/main.tsx` mounts the app; `src/app/` contains the root component and application styles.
- `src/components/` contains `TaskBoard` and the existing `Legacy*` components.
- `src/features/tasks/` groups task components, domain types in `model/task.ts`, and demo data in `data/seedTasks.ts`.
- `src/services/` defines `TaskRepository` and its local-storage implementation.
- Tests sit beside implementation files; `src/test/setup.ts` provides shared cleanup and DOM matchers.
- Component styles use adjacent `*.module.css` files. There is currently no dedicated asset directory.

## Coding Style & Naming Conventions

Match existing code: two-space indentation, single-quoted strings, and no semicolons. Use PascalCase for React components and their filenames, camelCase for functions and variables, and explicit `import type` for type-only imports. Prefer function components and typed props. ESLint is configured; no dedicated formatter is configured. Keep user-facing text in Russian.

## Testing Guidelines

# Работа с задачами

- Для отображения задач и вычисляемых показателей используй список,
  уже загруженный в `TaskBoard`; передавай его компонентам через props.
  Не читай `localStorage` напрямую в UI-компонентах. Для загрузки
  и изменения задач используй `TaskRepository`.

# Готовность

- Перед сдачей запусти `npm run check` и `npm run build`.

Use Vitest with jsdom, React Testing Library, and `user-event`. Name tests `*.test.ts` or `*.test.tsx`. Prefer accessible role/label queries and assertions about observable behavior. For behavior changes, cover relevant success and failure paths, including persistence errors or invalid stored data. Inject repository doubles and deterministic IDs/timestamps where useful. No numeric coverage threshold is configured.

## Commit & Pull Request Guidelines

Git history currently contains only `Initial commit`, so no established commit convention exists. Use concise, imperative subjects describing the change. PRs should explain the problem and resulting behavior, link relevant issues, and report validation commands. Include screenshots for visual changes.

## Architecture Notes

Route new persistence operations through `TaskRepository`. Preserve versioned storage validation and recovery behavior. Search is intentionally absent as a course exercise; add it only when requested.
