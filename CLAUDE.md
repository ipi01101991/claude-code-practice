# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**Flowlane** — a Kanban project-management web app (installable PWA). The whole app is `index.html` (~1,900 lines: CSS, markup and JS inline), plus `manifest.webmanifest`, `sw.js` (offline service worker) and `icons/`. No build step, no package manager, no tests. External dependencies: Google Fonts (Inter, Sora) and `@supabase/supabase-js` (pinned UMD build from jsDelivr).

Git repo: `ipi01101991/claude-code-practice` (branch `main`). Backend: Supabase project `claude-code-practice` (ref `kvvyhyeqylxmzhlrlfqo`), table `public.flowlane_state` — one row per user `{ user_id, data jsonb, updated_at }`, RLS limits each user to their own row.

## Running

Serve the folder over HTTP so the service worker and manifest work: `.claude/launch.json` has a `flowlane` config (`npx http-server` on port 5173). Opening `index.html` via `file://` still works, minus offline mode. There is nothing to build, lint or test. Verify changes by reloading the page and exercising the feature.

**When you change any shell file, bump `VERSION` in `sw.js`** so installed copies pick up the new version.

To reset to the seed data, clear the `flowlane:v1` key in localStorage (DevTools → Application, or `localStorage.removeItem('flowlane:v1')`) and reload.

## File layout

The file is split into numbered sections marked by `/* ==== N. NAME ==== */` banners — use them to navigate (grep `^   [0-9]+\. `):

- **CSS (1–8):** design tokens (CSS variables in `:root`, dark-mode overrides on `html[data-theme="dark"]`), shell, header, pages, board, modals/menus/toasts, responsive breakpoints (1080 / 860 / 520px).
- **Markup:** an inline SVG sprite (`<symbol id="i-*">`, used via `<use href="#i-name"/>`), sidebar, topbar, two pages (`#page-home` dashboard, `#page-board`), and overlays (`#taskOverlay`, `#archiveOverlay`, `#kbdOverlay`, `#authOverlay` sign-in/account), plus a shared floating `#menu` and `#toasts`.
- **JS (1–18):** constants → storage → state → utilities → persistence/undo → toasts → filtering/sorting → rendering → floating menu → task modal → task actions → column actions → drag & drop → overlays → import/export → event wiring → keyboard shortcuts → init.

## Architecture

**State model.** One global `state` object: `{ activeBoardId, theme, me, boards: [{ id, name, columns:[{id,title,collapsed}], tasks:[...], activity:[...] }] }`. Tasks live in a flat `board.tasks` array and reference their column by `colId`; **array order within a column is the manual sort order**. `ui` holds transient view state (current page, search, filters, sort) and is not persisted. Helpers `board()`, `task(id)`, `column(id)` always resolve against the *active* board.

**Mutation pattern — follow it for every change:**
1. `pushUndo()` — snapshots the whole `state` as JSON (stack capped at 30).
2. Mutate `state`.
3. `commit(activityText?)` — optionally logs an activity entry (HTML string; wrap user text in `esc()`), debounces a save (250 ms), and calls `renderAll()`.

`undo()` pops a snapshot and re-renders. Toasts often offer an "Undo" action wired to `undo`.

**Rendering is full re-render via `innerHTML`** (`renderChrome`, `renderDashboard`, `renderBoard`, `taskHTML`). Always pass user-supplied text through `esc()`. Event handling uses delegation on containers (e.g. `#board`, `#archiveBody`) with `data-*` attributes, so re-rendering doesn't need listener re-binding.

**Task modal uses a draft copy.** `openTaskModal()` deep-clones the task into `draft`; checklist/attachment/comment edits mutate `draft` only. Nothing touches `state` until `saveTaskModal()`, which replaces the task in `board.tasks`.

**Persistence (`Store`, section 2).** `Local` writes `window.storage` → `localStorage` → memory under key `flowlane:v1`; this cache is always written. When signed in (Supabase email + password auth, `session`), `Store.save` also marks `Meta.dirty` and `scheduleCloudPush()` upserts the whole state to `flowlane_state` (800 ms debounce). `reconcileWithCloud()` decides which copy wins on sign-in/reload (cloud by default; this device's unsynced newer edits; or asks if edits were made while signed out). `pullIfNewer()` fetches other devices' changes when the tab becomes visible or comes back online. Sync status is shown by `renderAccount()` on the sidebar `#btnAccount`. Signing out clears the local copy (the data stays in the account). Metadata lives under `flowlane:v1:meta`. On load, `normalise()` fills missing fields with defaults — when adding a new task/board field, add its default there so older saved data keeps working; also add it to `seed()`'s `mk()` and `blankTask()`.

**Column "kind" is inferred, not stored.** `kindOf(col)` buckets a column into todo / progress / done by title regex (e.g. "done", "review", "backlog"), falling back to position (first = todo, last = done). This drives the dashboard stats and whether a task counts as done/overdue (`isDone`, `dueState`).

**Drag and drop** uses native HTML5 DnD on `#board`: a shared `.placeholder` element marks the drop index for tasks; columns become `draggable` only when the pointer goes down on their header. Drops call `moveTask(id, colId, index)` where `index` counts only non-archived tasks in the target column. Manual order is hidden when a non-manual sort is active.

**Board switcher** (`#boardSwitcher`) is physically moved between the topbar and a `[data-slot]` in the current page by `placeSwitcher()` at the 860px breakpoint.

## Things to know

- Team members (`MEMBERS`) and labels (`LABELS`) are hard-coded constants, not user-editable data. `state.me` is the current "working as" member.
- Attachments store only file name and size — nothing is uploaded or read.
- `exportBoard()` / `importBoard(file)` exist but no UI calls them (the buttons were removed); they're callable from the console.
- Keyboard shortcuts (section 17): `N` new task, `/` search, `1`/`2` pages, `C` add column, `D` dark mode, `Ctrl+Z` undo, `?` shortcut list, `Ctrl+Enter` save in modal, `Esc` close. The `#kbdOverlay` list must be kept in sync by hand.
