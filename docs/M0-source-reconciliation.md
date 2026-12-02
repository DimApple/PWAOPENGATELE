# Source reconciliation: 1.0.2 source vs deployed 1.1.0-alpha.2
2026-12-02

## Method
1. Extracted `OpenGate-1.0.2-Source.tar.gz`, repaired the lockfile as `packaging/build-release.sh` does (`pdf-lib@1.17.1`), ran `npm ci`, `typecheck`, `vitest` and `build` (Node 22.23, Electron binary download skipped).
2. Compared `dist/assets` with this repo's `assets/`: chunk names, byte equality, then every **string literal** and **CSS rule**. Identifier renaming makes structural diffs of minified code meaningless, but literals and CSS survive minification.

## Build health (1.0.2)
- `tsc -b --noEmit`: clean.
- Tests: **337/338 pass.** `src/callsheet.test.ts:54` fails in UTC and Europe/Berlin and passes in America/Los_Angeles. **Real bug:** call-sheet sunrise is formatted in the machine's timezone, not the location's.
- Build: succeeds, and produces **the same 47 JS/CSS chunks** as the deployment. 79 of 122 asset files are byte-identical. Nearly all the rest differ only because they reference the main bundle's hashed filename.

## What the deployed build has that 1.0.2 source lacks
These are all the human-readable differences found: 49 literals and about 12 CSS rules. Several of the 49 literals are the same few changes seen from different angles.

| # | Change | Evidence in deployed bundle |
|---|---|---|
| 1 | Version `1.1.0-alpha.2` | literal |
| 2 | **PWA status panel on Home**: "Ready for offline use" / "Preparing offline files…" / "Offline installation unavailable", an "Install OpenGate" button, "Update downloaded. Close all OpenGate windows and reopen to update.", and "Projects are stored in this browser. Export .opengate backups regularly." Hidden when `location.protocol === 'opengate:'` (Electron). | `.pwa-home-status` + CSS |
| 3 | **Different service worker generator.** Deployed `sw.js`: `opengate-pwa:<scope>:` cache prefix, version-stamped cache name, "App assets only; project data stays in IndexedDB". The 1.0.2 `vite.config.ts` still emits the older `open-gate-<timestamp>` worker. | `sw.js` |
| 4 | **Phone workspace switcher** (3-column grid of workspace buttons in the phone drawer) | `.phone-workspaces` + CSS |
| 5 | **Responsive tables**: copies each `<th>` text into `td[data-label]` so tables can stack on phones | `:scope > thead > tr:last-child > th` |
| 6 | Phone screenplay page: 15px/1.45 with `overflow-wrap:anywhere` (1.0.2: 12.5px/1.25) | CSS `.script-page` |
| 7 | Platform-aware shortcut labels: `⌘S`/`Ctrl+S`, `⇧⌘S`/`Ctrl+Shift+S`, and "⌘/Ctrl+1–8: element types" in the script status bar. Replaces "Saved in this browser. ⌘S saves a file too." | literals |
| 8 | **Project Folders** returns to the Home sidebar (`app / office / folders / resources`), with `home-benefit` cards | literals |
| 9 | Small layout fixes: Office library toolbar wraps; Home project controls go full width | CSS |

**Nothing in the delta touches the data model, schema, persistence or exports.** Every PDF/XLSX export chunk is the same size, and every difference there is a hash reference. So projects saved by the deployed PWA are compatible with 1.0.2 code as far as this comparison can show. A real round-trip test on an actual exported project is still required before relying on that.

## What 1.0.2 has that the deployment lacks
Nothing beyond the version string and the old "Saved in this browser" hint that #7 replaced.

## Limits of this comparison
- It detects **text and style** changes. A pure logic change with no new strings, such as a different sort order or a fixed off-by-one, would not show up. The near-identical bundle size (+3.7 KB, mostly explained above) makes a large hidden change unlikely, but it can't prove there are none.
- It can't recover the original source of the delta; it can only specify it. Items 1–9 must be re-implemented. They're small and well-bounded.

## Recommended next steps
1. Put the 1.0.2 tree in git **as-is** (a commit called "1.0.2 baseline"), in its own repository. Don't use this deploy repo for it.
2. Port items 1–9 as a single, reviewable "1.1.0-alpha.2 reconstruction" commit, rebuild, and re-run this string/CSS comparison until it shows only hash noise.
3. Fix the sunrise timezone bug, or at least pin `TZ` in the test, so CI is green on any machine.
4. Then start Milestone 1.

## Outcome (2026-12-02)
The 1.0.2 source is in `DimApple/OpenGateLEv3` (`main` = untouched baseline). Branch `claude/quirky-johnson-j09lmr` reconstructs 1.1.0-alpha.2:
- **Corrections to the table above:** items 5 (responsive tables) and 8 (Project Folders) already existed in 1.0.2. They were false positives caused by different minifier output.
- **Found later, from the changelog bundled inside the deployed app:** the Levi shell is used in wide web windows, not only the desktop app. The phone drawer hides Settings when a share link forbids Setup. 1.0.2 also gave the phone drawer the *unfiltered* tab list, so "Show all tabs" listed tabs a share link hides. That is fixed.
- **Verification:** built CSS is byte-identical to the deployed CSS. The JS has the same token and identifier counts. Headless-browser runs of the rebuild and the deployed site behave identically, with 0 differing pixels on three screens.
- **Not restored:** the original web-only build target and its tests. Phone access to Office templates is unverified.
