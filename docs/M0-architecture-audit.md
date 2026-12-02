# Milestone 0: Codebase Audit and Architecture Assessment
OpenGateLE expansion (OpenSet + OpenPlot), audited 2026-12-02

## 0. Verdict: blocked on source code

**This audit found no implementation work that can safely start yet.** The brief's assumptions don't match the code, and the source for the build you actually ship is not in any repository this session can reach.

| Brief assumes | What exists |
|---|---|
| Electron desktop app | **React 18 + TypeScript + Vite PWA.** No Electron, no `main` process, no IPC. It is installable as a PWA and runs offline through a service worker. |
| Source in `PWAOPENGATELE` | `PWAOPENGATELE` holds **only the minified, compiled bundle** (`assets/*.js`, about 8.7 MB): no `package.json`, no source, no sourcemaps, no tests. It's a GitHub Pages deploy target. |
| Source = deployed app | The only source available is `DimApple/opengateleviedition`, a fork of upstream Open Gate at **v0.9.0 (2026-11-03)**. The deployed build is **`1.1.0-alpha.2`** and contains Levi-specific code (`levi-plan-tabs`, a `PlanWorkspace` with Shot List/Split views, the "OpenGate Levi Edition" title). **None of that Levi code exists in the fork.** |
| `.levi` archive format | Not present in the source or in the bundle. Project files are `.opengate` (with `.slateline` as the legacy name). |
| Resolve-style bottom navigation | v0.9.0 uses a **left sidebar** and classic menus. Whatever the Levi build does, its source can't be seen. |

**Required before Milestone 1:** push the real source of `1.1.0-alpha.2` (the Levi Edition working tree) to a repository, or confirm it's lost. Do not develop on the v0.9.0 fork if a newer Levi tree exists: every change made there would have to be hand-merged into code nobody has reviewed. Hand-patching minified bundles is not an option. It is unreviewable, it breaks on every rebuild, and it violates engineering rules 1 and 2 of the brief.

Everything below describes the **v0.9.0 source**. Use it as the baseline for planning, and check it against the Levi tree once that tree turns up.

## 1. Stack and entry points

- `index.html` → `src/main.tsx` → `src/App.tsx`. The build uses Vite 5 and TypeScript 5.6 (`tsc -b && vite build`).
- State lives in **zustand** with **immer** drafts (`src/store/project.ts`). Edits go through `update(fn, label)`, and the label feeds undo history.
- Persistence is **Dexie (IndexedDB)** in `src/store/db.ts`, with tables `projects`, `media`, `sync`, `meta` and `fileHandles`. The **whole project is one JSON document**. Media blobs are stored separately, keyed by `projectId`.
- Collaboration and sync use **Yjs** with `y-prosemirror`, plus a `relay/` server for sharing. Per-tab edit permissions go through `canEdit('<channel>')`.
- The screenplay is edited in ProseMirror (`scriptDoc`). Scenes are **derived** from the script (`src/script/derive`), with extra per-scene data in `sceneMeta: Record<sceneId, SceneMeta>`.
- Tests: **38 Vitest files**, using jsdom and fake-indexeddb. CI (`.github/workflows/pages.yml`) runs `vitest run`, then the build, then the Pages deploy.
- Licence: GPL-3.0-or-later. New code must stay compatible with it.

## 2. Persistence, schema and migration

- `SCHEMA_VERSION = 5` (`src/model/defaults.ts`). `src/store/migrate.ts` performs an **additive merge**: it fills missing fields with defaults and coerces types. It has no per-version migration steps.
- Saving goes to IndexedDB, with optional file-system handles (`fileHandles`) and a project-folder export (`src/io/projectFolder`). Recovery relies on IndexedDB plus script drafts (`drafts`, `autoDrafts`).
- **Risk:** the additive approach works for new optional arrays. It will not cope with renames, splits, or moving data into separate stores. Before OpenSet/OpenPlot add complex nested data, `migrate.ts` needs ordered, tested `vN → vN+1` steps, with fixture projects for every historical version.

## 3. What already exists, mapped to the brief

This is the central finding. **Most of OpenSet and a meaningful piece of OpenPlot already exist.** The brief reads as if they don't.

| Brief module | Existing code (v0.9.0) | Status |
|---|---|---|
| OpenSet: Script Breakdown | `BreakdownTab`, `categories`, `elements: BreakdownElement[]`, `breakdownPdf` | **Exists.** Extend it (shot association, cross-scene report) rather than rebuild it. |
| OpenSet: Shooting Schedule | `ScheduleTab` (stripboard), `src/schedule/engine.ts`, `CalendarTab`, `ics.ts`, `schedulePdf` | **Exists.** It lacks company moves, setup and shoot estimates, and crew requirements per day. |
| OpenSet: Call Sheets | `src/schedule/callsheet.ts`, `callSheets: Record<dayId, CallSheet>`, `callSheetPdf` | **Exists**, and it's generated from the schedule with per-day overrides. Audit the fields against the brief's list. |
| OpenSet: Crew | `crew: CrewMember[]`, `ContactsTab`, `contacts` | **Partial.** It lacks availability, day assignments and emergency contacts. |
| OpenSet: Equipment | `gear?: GearItem[]` (category, qty, source own/rent/borrow/buy, rate, sceneIds) | **Partial.** It lacks serials, manufacturer/model, condition, checkout and per-day assignment. |
| OpenSet: Day Out of Days | `src/schedule/dood.ts`, `doodPdf` | Exists, though the brief doesn't mention it. |
| OpenSet: Dashboard | `HomeScreen`, `SetupTab` | Only a project-level home. **New work.** |
| OpenSet: Production Reports | `ShootTab` (on-set logging) and `tabs/reports` | **Partial.** Check what `ShootTab` records (takes? completion?). |
| OpenSet: Continuity | No model found | **New.** |
| OpenPlot: Location/Lighting/Camera/Blocking | `ShotDesignerTab.tsx` (516 lines), `src/visualize/plan.ts`, `plans?: ScenePlan[]` | **Exists, in simple form**: a top-down per-scene plan with actor, camera, light, prop, wall, door, window and text elements; a feet grid; lens-derived FOV cones (`fovDeg`, `SENSORS`, `FOCALS`); light Kelvin colours; a background image with scale; and **cameras linked to Shot List entries and lights/cameras feeding the gear manifest** (`syncPlanGear`, `fromPlan`). |
| OpenPlot: Multiple setups per scene | `ScenePlan` has a `sceneId`, apparently one per scene | **New** (a setups layer). |
| OpenPlot: Comparison, revisions | none | **New.** |
| OpenPlot: Export PNG/PDF | `planImage.ts` (scale bar, image) | **Partial.** SVG/PDF plots and equipment lists are new. |
| Undo/redo | App-level history (labelled immer updates, Yjs undo) | Exists globally. A separate command stack for the canvas would **conflict** with it (see risks). |

## 4. Reuse / extend / refactor / build

- **Reuse directly:** the zustand/immer store and `update()`, Dexie media storage, the jsPDF export pipeline (`src/pdf/*`), the ID scheme (`model/ids.ts`), the units system (`model/units.ts`), the `askConfirm`/`toast`/`ActionSheet` components, the reference library, and the sync permission channels.
- **Extend:** `GearItem` (serial, make/model, condition, checkout), `CrewMember` (availability, emergency contact, day assignments), schedule days (moves, estimates), `BreakdownElement` (shot links), `ScenePlan` → setups with revisions, `migrate.ts` (versioned steps).
- **Refactor (small, justified):** `ShotDesignerTab.tsx` mixes model, interaction and rendering in one 516-line component. The brief's separation of data, scene, render, interaction and export calls for extracting the model and geometry into `src/visualize/` **before** adding features. This must be done behind tests, without changing behaviour.
- **Build new:** the production dashboard, continuity records, daily production reports (unless `ShootTab` already covers them), setup comparison, SVG export, and a floor-plan editor with dimensions and snapping.

## 5. Risks

1. **Missing Levi source** (see §0). This blocks everything.
2. **Single-document persistence.** The whole project is serialised on every save, and it already carries the budget, docs, boards and drafts. Adding diagram revision history inline will bloat saves and Yjs sync. Revision snapshots should go in a separate Dexie table or be gzip-compressed, as `ScriptDraft` already does.
3. **Undo model.** The brief wants command-based undo for OpenPlot, but the app already has labelled-snapshot undo integrated with Yjs. Two stacks means Ctrl+Z behaves unpredictably. Recommendation: **express canvas commands as labelled `update()` calls** and coalesce drags (one history entry per drag). Don't add a second stack.
4. **Derived scenes.** Scene IDs come from the script doc. Orphan protection (brief Part VI) must hook into scene deletion inside the *editor*, which is harder than a delete button. There is already a `sceneVariants`/`links.ts` mechanism to study first.
5. **Sync channels.** Every new data area needs a `canEdit` channel and a permission entry, or shared projects will expose it read/write to everyone.
6. **Platform.** "Linux/Windows packaging" in Milestone 6 implies wrapping the PWA (in Electron or Tauri). That is a new dependency and a separate decision, not an existing foundation to "retain".

## 6. Proposed sequence once the source is available

1. **M0b:** diff the Levi tree against upstream v0.9.0 and record what Levi changed. Get `npm ci && npm test && npm run build` green and record the baseline.
2. **M1:** move `migrate.ts` to ordered version steps with fixtures; add `setups`, `continuity` and `reports` collections; add scene-reference validation.
3. **M2/M3 (OpenPlot):** extract the Shot Designer model, then add setups, revisions, comparison and SVG/PDF export. **Build on the existing Designer, don't replace it.**
4. **M4/M5 (OpenSet):** a dashboard over existing data; extend crew, gear and schedule; continuity; daily reports.
5. **Decide whether "OpenSet/OpenPlot" are new workspaces or re-groupings** of existing sidebar sections (Breakdown, Schedule, Visualize). This is a product decision, not an engineering one.
