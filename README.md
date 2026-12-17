# Papa Golf CookBox — 1.15 TEST

Label generator added to the exact 1.11 TEST release, which was built on the 1.10 TEST archive (which includes the prior 1.09 recipe packs and Taste Panel persistence fix). Existing schema and localStorage key `cookbox-recipe-lab-v1` are unchanged. Existing records are not deliberately rewritten; new features add optional fields to the same data object.

## Update safely

1. In the currently installed CookBox, go to Backup → Export Complete App Data. Save the JSON in Files / iCloud Drive; verify that it exists. Keep it until testing is complete.
2. Upload the unopened `CookBox-v1.15-TEST.zip` using the existing GitHub deployment workflow, as for earlier releases. The ZIP has a single version-named enclosing folder containing exactly the six runtime files.
3. Use the CookBox Refresh button once deployment has completed; confirm `1.15 TEST` in the header. Keep the existing origin / URL / installed Home Screen app. Do not clear website data or uninstall the app. If the old service worker remains, close and reopen CookBox, then use Refresh again.
4. Verify your saved trials, participants and recipe book before starting production. If data appears missing, stop and retain the old backup. Import only after reviewing the restore preview; it replaces app data.

## New in 1.13 — Product Label Generator

- Open an **Approved** recipe in the Recipe Book, then expand **Generate Product Labels · 60 × 40 mm**. Drafts and unapproved reference recipes do not offer labels.
- The label uses the approved name and version, ingredient names only (explicit zero-quantity ingredients omitted), 150 ml default volume and local production date. Edit bottle volume, date and print count if needed. This is a trial label, not a complete commercial food label.
- **Use desired yield** suggests full bottle count and leftover volume based on the selected recipe yield, not actual measured bottling. Confirm the physical number of bottles before printing.
- **Share Label PNG** opens the iOS share sheet when file sharing is supported, otherwise downloads. **Save Label PNG** exports one reusable image; set the number of copies in your NIIMBOT app. Select 40 × 60 mm media in the NIIMBOT app and import/fit the image without stretching. At 203 dpi the landscape bitmap is 480 × 320 px, rotated feed orientation 320 × 480 px. Optional 300 dpi uses 709 × 472 px or rotated 472 × 709 px. Physical size is set in the printer app; PNG pixel size alone does not force print dimensions. The exact NIIMBOT model and supported import workflow still need device confirmation.
- **Print Labels (AirPrint)** prepares one exact-size page per copy and opens the system print dialogue (up to 100 pages). It requires a compatible printer and custom media size; this is not direct NIIMBOT Bluetooth printing. Normal iPad Safari does not expose Web Bluetooth. No experimental direct Bluetooth command is included. **Copy Label Text** provides plain text as another fallback.
- Browser tests with simulated localStorage passed for preserved batch records, approved label title/version, 150 ml default, 8 bottles + 50 ml from 1.25 L, 203/300 dpi dimensions and rotation, 10 bottles at 1.5 L, invalid volume protection and ten print pages with simulated print dialogue. Preview visually checked; no page errors. Actual iPad sharing, native printing, NIIMBOT import and physical sizing remain untested.

## Retained 1.11 improvements

- Screen wake lock is requested by default while CookBox is visible, released when hidden/backgrounded, with remembered sun toggle and active/unavailable indication. Manual device lock and system power rules still apply.
- Large default interface (approximately twice previous text sizes), Aa cycles 200%, 150%, 100%, 250%; two ingredient columns on wider iPad screens, one on narrow devices. Staining ingredients displayed last; saved ingredient arrays and technical method sequence remain unchanged.
- Native Apple Voice Control-friendly field names, sticky previous/next field and next ingredient navigation, active field outline/scroll, voice help. Initial iPad Voice Control setup still required. Try “Tap Desired Yield litres” then dictate “one point two five”; direct one-phrase Siri parameter commands are not implemented.
- Batch save button shows green Batch Record Saved only after localStorage write/read verification, returns to normal on unsaved edits. Existing ID updated rather than duplicated. Red retry state on storage failure. No artificial delay is added to synchronous saves.
- Saved Taste Panel participant names populate the dropdown; new trial ratings start blank. Feedback editing on saved trials preserves the 1.10 persistence behaviour.
- Wet pulp is the routine measurement; optional dry/extraction fields are collapsed. First valid saved wet/dehydrated pair per recipe version establishes a fixed estimate factor; an explicitly recorded dehydrator input or all-pulp-dried checkbox establishes denominator. Estimated values do not overwrite actuals. The source batch ID is retained. If existing data lacks confirmed denominator, it must be confirmed before a baseline is established. Approved recipes inherit the source trial's working baseline. No generalisation across unrelated recipes.
- Approve & Add to Recipe Book from a saved trial / Trials screen. Uses actual prepared weights, recorded gross/count and measured yield; flags missing actual prepared measurements. Creates a new approved version and retains original trials and old versions. Source trial recorded. The existing recipe method is retained, with actual trial notes appended if supplied; review textual method quantities for scaling.
- Desired Yield control at top of opened recipe, direct numeric input and ±1 L, ±100 ml, ±50 ml (or corresponding weight/portion steps), reset, automatic quantities and cost recalculation. Existing recipes without reliable yield cannot be volume-scaled; old yield text is labelled a reference estimate unless an actual approved yield exists. Cooking times and method quantities are not automatically rewritten. Equipment capacity requires user review.
- Recipe Shopping Cart retains multiple recipes and their selected sizes, allows changes and removal, combines compatible canonical product quantities, flags estimated/unknown purchase requirements, groups by shopping department, check-off, manual extras, known stock deduction toggle, estimated costs and copy/share to native share sheet. Apple Notes/Reminders destination availability and whether reminders become individual items depend on iPadOS; direct silent writes and dedicated Shortcut are not implemented. Categories use existing product metadata plus name rules; review unusual items.

## Prior 1.11 verification

JavaScript syntax check passed. Chromium test with inline packaged HTML and simulated localStorage (navigation to local HTTP/file URLs blocked in test environment) passed: fresh startup, desired yield 1.25 L and +50 ml, cart add, ingredient ordering, field focus, batch save status, and migration of representative 1.10 data preserving saved batch contents; remembered participant selection with fresh scores, fixed 20% pulp baseline estimating 60 g from 300 g, save confirmation reverting on edit, approval of exact actual weights and measured 800 ml yield, and two-recipe cart consolidation. No JavaScript page errors in those tests. No real iPad or production data were accessed. Wake lock, native voice dictation, Apple share sheet, GitHub workflow, live service worker update and actual device layout still require device/deployment testing. The release is TEST, not production-validated.


## v1.13 label refinement
- Branded 60×40 mm product labels with WILD mark and range text.
- Product code (for example R1) and version (for example V2).
- Ingredient names only; no ratios or quantities.
- Claims: 100% JUICE, NO ADDED SUGAR, NO ADDED WATER, suppressed when ingredients indicate otherwise.
- Default 150 mL and local production date.

## v1.14 TEST
- Recipe Book always opens with all categories and recipes collapsed. Compact title/version rows; select one to expand. Closing its category clears the selected recipe. Search/filter narrows the categories without auto-expanding.
- Adjust recipe / restore ingredient: choose earlier recipe version or measured saved trial, exact grams or yield-reference scaling, or enter a manual prepared quantity. Requires reason and confirmation. Creates a new approved recipe version with revision provenance; existing trials and feedback untouched. Output is an estimate, not an actual trial; missing purchase weights are not fabricated.
- Home first two tiles occupy equal halves on iPad and narrow screens. Existing storage key, catalogue, labels and runtime assets retained.
- Verification: Chromium inline HTML with simulated localStorage passed collapsed category and recipe navigation, collapse/reopen, sample WILD HEART 15 g to 5 g rollback and new approval, unchanged saved trials, and no page errors. Physical iPad, actual user records, live service worker and GitHub deployment not tested.

## v1.15 TEST — Desired Yield controls

- Minus and plus controls are adjacent in three matching increment rows on the left. Desired Yield input and live output are on the right, including narrow phone layouts. Existing increments, limits, direct entry, recipe scaling, reset and cart logic are unchanged.
- Retains the v1.14 collapsed Recipe Book and recipe revision workflow. No changes to saved data schema or localStorage keys.
