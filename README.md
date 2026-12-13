# Papa Golf CookBox 1.04 TEST

## Release notes
Recovered 1.03 TEST (product catalogue, pricing, inventory and shopping) plus the 1.01 PWA shell. Adds 18 WILD draft recipes from the two supplied posters, without replacing matching name/version records. WILD RESET tested baseline remains separate from draft v2. Adds recipe JSON/pack paste or upload. Formulations, shelf life and nutritional claims are not commercially validated.

## Deploy
Upload all six files from this folder to the existing repository root and commit, or upload the intact versioned ZIP using the separately installed CookBox ZIP workflow. Keep the repository and Pages URL unchanged. Export Complete App Data before upgrading. Check the visible 1.04 TEST version. Do not clear site data. Refresh online to update the service worker. No cloud database or live sync; each device retains its own records. Dated JSON backups are separate and must not be uploaded to a public repository.

## Compatibility
LocalStorage key `cookbox-recipe-lab-v1`, schema 1 retained. Existing recipe versions, batch records, current draft, catalogue, shopping data are kept; existing name/version entries are not replaced. New content appears under Develop, not the approved recipe book. Backup and recovery remains available. New devices get seeded benchmark and draft recipes. Casting/AI/camera features remain roadmap placeholders.

## Verification
JavaScript syntax and Chromium DOM tests passed using simulated device storage (startup, existing records, navigation and duplicate import). TEST release; physical iPhone and GitHub deployment verification still required.
