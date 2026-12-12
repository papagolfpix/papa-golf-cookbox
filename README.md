# Papa Golf CookBox 1.01 TEST

## Orientation update
PG-UI / CB-LAYOUT supports automatic portrait and landscape reflow; no orientation lock or page reload. Landscape gives recipe ingredients and method separate columns. Casting itself remains unimplemented. Local storage key and schema unchanged.

## Deployment
Upload the files in this directory to one HTTPS static site (e.g. a separate GitHub Pages repository). Open index.html in Safari, then Share > Add to Home Screen. The standalone HTML is also provided separately for desktop/browser evaluation; iOS Files previews may not execute JavaScript. No server or account is configured. Hosting and physical iOS acceptance testing are pending. The optional service worker caches the application shell only; the local database is not a cloud backup.

## Data and compatibility
LocalStorage key `cookbox-recipe-lab-v1`; existing Recipe Lab schema 1 is retained with optional fields for recipe family/category, parent version, equipment, source, yield, commercial notes, approval timestamp, and batch output/method notes. Data remains per browser/origin; moving from the old file to a hosted site requires exporting Complete App Data JSON from the old app, then importing through Backup & Recovery, reviewing counts and exporting the safety backup before replacing. No live sync; do not maintain parallel device edits. The seed is the existing WILD RESET baseline and WR-001 trial, not a new validated recipe. Only a linked saved trial enables approval; a user confirmation then supersedes the previous current version in the same family. Old records remain in Development. An externally sourced recipe can be entered as Reference without claiming it was tested. The reference weights editor uses grams only in this build.

## Reusable block register
- PG-UI: shared CookBox dark/lime tokens, responsive navigation, tile, form, card, status styles.
- CB-DB: `fresh`, `persist`, local schema 1, `validateRecipe`, `validateBackup`.
- CB-BOOK: `bookRecipes`, `renderBook`, `drawBook`, `recipeBody`, `ingredientTable`.
- CB-VERSION: `family`, `nextVersion`, `renderEditor`, `publish`; explicit approval and preserved superseded records.
- CB-TRIAL: `newBatch`, `renderBatch`, `renderHistory`; optional general food and juice outputs.
- CB-METRICS: `metrics`, `stats`, `showMetrics`; missing observations excluded.
- CB-BACKUP: `exportComplete`, `shareComplete`, `makeSnapshot`, `previewRestore`, CSV exports and manual ChatGPT JSON handoff.
- CB-SHELL: `renderHome`, `go`, `renderPlanned`; future modules are placeholders.
These are function-level blocks reused/adapted from the existing Recipe Lab, not independently packaged or certified Magic Dragon source modules. Preserve this baseline; later extract stable adapters and automated tests before production.

## Verification
JS syntax checked. Chromium DOM smoke test used injected storage because browser navigation is restricted in the test environment: opened seed recipe, cloned v2, recorded trial, approved and confirmed previous recipe removed from active book, rendered again, downloaded complete JSON, checked phone-width home layout. Actual Safari persistence, installation, backup share sheet, restore migration, and service worker behaviour require device/host testing. No backend or AI integration is active. Cameras deferred.
