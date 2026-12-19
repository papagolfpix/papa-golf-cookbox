# CookBox v1.32 TEST — Dough experiments and compact timer

- Single-row timer: tap the displayed time to adjust minutes; while running or paused it is a read-only countdown. Start/Resume, Pause, Stop, Reset and optional reminder remain. Help moved to Menu.
- Seven standard bread/pizza references, including new thin & crispy, Neapolitan-inspired (home oven), and thick pan styles. Separate 50/50 beer/water trial recipes for rolls and pizza bases; tap Try beer & water on each unchanged dough reference to create its own variant. Beer contains alcohol; residual alcohol may remain. Adjust, scale, cost and test independently.
- Expanded offline technique illustrations, including matched before/after proofing, realistic hand technique, bake and frozen finishing stages. Images are generated illustrative guidance, not measured results.
- Original recipes, data storage key, backup schema, approved icon and guided workflows are retained. New timings are starting trials, not kitchen-validated.

# CookBox v1.31 TEST — Compact kitchen navigation

Based on v1.30 TEST. The original nine navigation destinations, refresh, Screen wake control, text-size adjustment and Voice help move into one native Menu dropdown. Header always shows CookBox, version, current page, truthful short wake status, and text-size percentage. Full wake status remains in the menu. The menu closes on navigation, outside tap or Escape. Navigating away from a guided session saves it and leaves a running timer with its existing limitations.

Repeat, Back, Next/Finish and the current step/progress bar are now together at the top of guided preparation; the progress/control strip stays visible below the compact header while scrolling. No duplicate controls. Instructions and illustrations still open as before. Timer card has tighter spacing and concise idle reminder copy; the setup and existing reminder warnings remain unchanged. JavaScript syntax, simulated upgrade/regression, menu markup/current-page status, guided control placement and navigation with a running timer passed. Physical iPad and actual browser layout tests remain pending (the local browser executable is unavailable). No changes to recipes, database, icon or backup format. Export a complete backup before your usual update; keep the existing Home Screen shortcut. 

---

# CookBox v1.30 TEST — Technique help expanded by default

Based on v1.29 TEST. Each guided step that contains How to do this opens it automatically, including the existing illustrations and text. Its native chevron still allows manual collapse. New steps reopen by default; Full method, AI prompt, and the other accordions keep their existing collapsed state. Steps without technique help do not show an empty panel. No change to recipes, saved data, timers, baking options or icon. JavaScript syntax and simulated guided-step/regression tests passed. Physical iPad layout not separately tested.

---

# CookBox v1.29 TEST — Baking method at the baking stage

Based on v1.28 TEST. The approved icon, app identity, database key and all existing recipe definitions and user records are retained. Export Complete App Data before the usual GitHub upload; refresh the existing shortcut.

- Removes the standalone Bake Later section from each recipe. Start Preparing Recipe uses Bake & Serve by default. At final proof/preheat (rolls and baguettes) and at the bake step, switch between Bake & Serve and Par-bake & Freeze. Focaccia uses Bake & Freeze because it is fully baked before freezing. Pizza uses the same base par-bake, then either top and finish now or cool and freeze.
- Only the selected instruction, timer and subsequent serving or packing step are displayed. Switching before baking updates the temperature and bake timer; the unchanged proof countdown is retained. The bake timer locks the choice until reset. The mode persists when saving and resuming. Select before putting food in the oven; allow the oven to reach the displayed temperature. Existing v1.28 freezer/finish sessions remain resumable. 
- The freezer packing step includes a collapsed Finishing from frozen note. For already frozen products the quick Finish from frozen action is tucked at the bottom of the existing Full method chevron; no extra Recipe Book-level section. Print includes fresh and freezer instructions. AI metadata follows the displayed choice.
- Fully baked plain bread: cool completely before wrapping, use a cool dry cupboard briefly, 1–2 days as a conservative quality target in Samui, freeze surplus sooner in humid conditions. No guaranteed ambient shelf life. Discard mouldy bread. Perishable topped pizza leftovers: refrigerate promptly (within 2 hours / 1 hour above 32°C), use within 3–4 days refrigerated or freeze, not cupboard storage.
- Sources: https://www.kingarthurbaking.com/blog/2020/07/08/the-best-way-to-store-yeast-bread ; https://ask.fsis.usda.gov/article/How-do-I-handle-leftovers-safely . Previous par-bake trials remain unvalidated for these recipes. JavaScript syntax, simulated upgrades and recipe preservation, guided method selection, timers, mode resume, finished storage, scaling, print and AI tests passed. Physical iPad and kitchen trials not performed.

---

# CookBox v1.28 TEST — Bake Later

Based on v1.27 TEST. Keep the approved icon, identity, backup key and existing records. Export Complete App Data before uploading the ZIP through the usual GitHub workflow. Refresh existing shortcut and confirm 1.28 TEST.

- Original dinner rolls and mini baguettes: Recipe Book > Bake later — Freeze & Finish > Prepare & freeze or Finish from frozen. Separate guided preparation path, with matching preheat, bake, cooling and packing instructions, and a finishing step with adjustable timer. Resume saves the selected mode. Fresh method unchanged. Focaccia uses fully bake, freeze portions, refresh hot, rather than experimental par-baking.
- New scalable two-base pizza recipe in Bread & dough, as an untested reference. Base-only ingredients/costs, toppings separate. Prepare now or freeze set bases flat; finish topped later.
- Freeze at −18°C or colder; cool completely on rack, pack promptly, label as par-baked / finish before eating, date and quantity. Four-week quality target, not a shelf-life guarantee. Roll batch packaging of 4–6. Freezing does not kill harmful germs. 180°C / 5–10 min is an initial refresh check for fully baked rolls; true par-baked rolls require a potentially hotter/longer final bake. Bench and oven temperatures, time and crumb checks are trial guidance, not validated for the specific recipes. Do not eat uncooked dough. Test with thermometer and adjust for size.
- Existing recipe record and trial data unchanged; a single new pizza reference seeds only if missing. Options match original lean-dough recipes and step text, not incompatible revised recipes. Finish workflow excludes ingredients to introduce, except toppings are separate. Freezer workflow uses the same existing adjustable timers / reminder handoff limitations. Printed recipe includes both methods and per-step AI copy uses the selected workflow.
- References: https://www.kingarthurbaking.com/recipes/homemade-brown-and-serve-rolls-recipe ; https://www.homebaking.at/en/haback-baguette/ ; https://www.kingarthurbaking.com/blog/2014/04/25/homemade-frozen-pizza ; https://www.kingarthurbaking.com/blog/2023/12/20/freeze-bread ; https://www.foodsafety.gov/keep-food-safe/4-steps-to-food-safety . JavaScript syntax and simulated upgrade, recipe preservation, scaling, guided mode selection/resume, timer, print, and AI step tests passed. No recipe trial or live device deployment performed.

---

# CookBox v1.27 TEST — Temperature-aware bread proofing

Based on v1.26 TEST, preserving the approved design #2 icon, storage key, recipe records, existing functions and timers. Optional TEST update; export Complete App Data before installing through your usual GitHub workflow. Refresh the existing CookBox shortcut and confirm 1.27 TEST.

- Mini baguettes, dinner rolls and focaccia: concise benchmark bench temperatures (22–25°C); check earlier or use a cooler spot above this target. 25°C is a proofing-quality target, not a universal safety cutoff.
- Original lean doughs: optional covered chilled first or final rise at 4°C or colder, approximately 8–12 hours as a planning estimate, with early checks for overproofing. Prefer one chilled rise and use the dough's readiness, not the timer, to decide when to continue. Do not leave dough out overnight or taste raw dough. Cold proofing experimental, not individually trial-validated. The bench times are unchanged; use the existing adjustable timer for the selected option.
- Proofing options are present in the guided step, expanded technique help, Full method, print view and AI context. They match existing unchanged recipe/step records, without overwriting any saved formulas or trial data. Do not assume the same schedule for recipes revised with new ingredients such as eggs or milk.
- References: King Arthur Baking, *What is proofing bread?* https://www.kingarthurbaking.com/blog/2023/08/31/proofing-bread ; *Can you refrigerate bread dough and bake it later?* https://www.kingarthurbaking.com/blog/2021/09/28/how-to-refrigerate-bread-dough-to-bake-later ; FDA, *Handling Flour Safely* https://www.fda.gov/food/buy-store-serve-safe-food/handling-flour-safely-what-you-need-know .
- JavaScript syntax and simulated upgrade/regression, proofing display, data preservation, admin panel and timer checks. No actual iPad or recipe trial, live app deployment or service-worker update was performed.

---

# CookBox v1.26 TEST

Based on v1.25 TEST including the Admin beta profile panel, the approved app icon and all existing recipes. Export Complete App Data before deployment; upload the unopened ZIP via the usual GitHub workflow and Refresh. Confirm 1.26 TEST. Same app identity and database key.

## Guided preparation refinements
- Relevant ingredients and scaled quantities are shown directly (not collapsed); no ingredient panel on steps without ingredient additions/preparation, and no empty second column. Bread/focaccia steps use explicit per-step mappings, with reserved oil differentiated from fresh quantities. Original salad steps use their mapped ingredient IDs and avoid repeating steak as a freshly required amount. Legacy/generic recipes only show confidently named ingredients in relevant instruction steps; review and refine the method when needed. Gather Ingredients always remains a complete batch checklist. Recipe formulation/measurements are not modified.
- How to do this uses the full content width. On wider screens the illustrative photo and expanded explanation sit side by side, otherwise stack. Timer and Back/Next remain above the expanded detail.
- Timer controls: adjustable duration, Start/Resume, Pause, Stop (ends countdown; next Start begins full selected duration), Reset (restores selected duration, idle); current step state saved, using absolute deadlines. A running timer may continue in the foreground after leaving the guided screen; leaving the step itself or opening a different recipe asks confirmation before discarding a running/paused timer. A local audible alert is best-effort when the browser is active; iOS can suspend web apps and sound, so use an independent timer for safety-critical tasks.
- Optional **Set iCloud reminder** opens a user-created Apple Shortcut named CookBox Timer Reminder, passing URL-encoded JSON title and time. Create the Shortcut once (Get Dictionary from shortcut input, get title and due values, convert due to a date, Add New Reminder into iCloud list with an alert at that date/time). First check in Reminders and test a short timer. On iOS 26.2+ urgent reminders can alarm on the device chosen as your location in Find My, subject to permissions; turn Urgent on in Reminders if desired. Enable iCloud Reminders and notifications on both devices. The app cannot confirm creation or cancel/update an existing Apple reminder, so manually adjust/remove it if you pause/stop/reset/leave the step or change the timer. Copy reminder details is available as a manual fallback. No iCloud login, API credentials, or web-push server.
- References: Apple Reminders https://support.apple.com/en-us/102484 ; Set up iCloud Reminders https://support.apple.com/guide/icloud/set-up-reminders-mmbf52194b5a/icloud ; Shortcut URL scheme https://support.apple.com/guide/shortcuts/run-a-shortcut-from-a-url-apd624386f42/ios . JavaScript syntax checks and simulated upgrade/storage, Admin, step-specific ingredients, guide markup, timer transitions/deadline/persistence and Shortcut URL tests passed. Device-specific behavior and the user's one-time Shortcut have not been verified on an actual iPad/iPhone. TEST build.

---
# CookBox v1.25 TEST

Based on v1.24 TEST. Same icon, storage key, schema, existing recipes and guided cooking features. Export Complete App Data before deployment; upload the unopened ZIP via the usual GitHub workflow and Refresh. Confirm 1.25 TEST. Keep the existing Home Screen shortcut and verified backup.

## Admin panel and beta DEPLOY preparation

- Backup & Recovery > Administration > Open Admin panel. First time choose 4–8 digits, preferably six or more. The PIN is a local casual-access lock, salted PBKDF2 hash in local storage, not server authentication. Change the PIN after unlocking. Panel locks when leaving Backup or backgrounding the app. PIN and beta selections are separate local settings; they do not alter recipes/trials and are not in Complete App Data.
- Check optional beta functions and exact recipe versions, grouped by category. Home and Recipe Book are always included. Only guided cooking is on by default; no recipe version is selected initially. The owner TEST app retains full access, and toggles do not restrict or publish it.
- Export beta release profile (JSON) when at least one recipe is selected. This contains the selected recipe formulations, method, planned yield, equipment, guided step text and optional technique help, and chosen feature flags. It does NOT include the PIN, complete app backup, unselected recipes, owner trial history, taste feedback, prices, inventory, private receipt records or approval measurements. Review the selected recipe text before sharing. Some selected recipe notes may themselves be sensitive.
- Send this file to ChatGPT to build a separate beta DEPLOY ZIP, not to the public repository directly. **No beta package or deployment is built by this screen.** The beta package must physically omit unselected recipe sources and disallowed data, omit the Admin panel, and apply feature and route restrictions. Public GitHub source and app files are inspectable; a PIN, client-side hiding or obfuscation alone cannot enforce confidentiality. Updating your profile requires generating and redeploying a new beta package; no remote access-control service in this version.
- Each beta tester should have their own separate device storage. Do not share your Complete App Data backup. Never install a restricted beta package over your owner repo. If an approved beta recipe is a user-created recipe, the selected snapshot is included in the profile to make a curated package possible. References are marked as such, not as verified tester trials.
- TEST release. JavaScript syntax checks and simulated upgrade, PIN setup/unlock/change/lock, profile persistence, export exclusion and recipe-data preservation tests passed. No live deployment or direct iPad verification.

---
# CookBox v1.24 TEST

Based on v1.23 TEST, including the confirmed design #2 icon and all existing recipes. Export Complete App Data and verify the backup first. Upload the unopened CookBox-v1.24-TEST.zip through your usual GitHub workflow, refresh the existing CookBox shortcut and confirm 1.24 TEST. No data migration or changes to storage identity. This is an optional TEST release; install whenever you are ready to test the new guided techniques.

## Illustrated dough technique help
In the Recipe Book guided preparation, the original mini baguettes, dinner rolls and focaccia now show compact core instructions for relevant steps. Tap the native question-mark/chevron “How to do this” to reveal technique notes and an optional illustration. The explanation is collapsed at each new step. Existing Next, Back, Repeat, timers, recipe quantities, print, and AI prompt functions remain. AI prompts include the detailed technique context, not image bytes. Original bread recipe timings remain as agreed: hand kneading 8–10 min, mixer 5–7 min, with texture as the endpoint. Illustrations are AI-generated technique references (not verified photographs of an actual trial). All image assets are embedded in index.html for offline use. No separate files outside the six-file runtime package. The help is matched to exactly the original recorded recipe/step; it does not rewrite local records or overwrite a user-adjusted recipe. Future steps may use techniqueHelp containing short, lines, and optional image/alt keys. JavaScript syntax and simulated upgrade/storage/guide tests passed, including original recipe preservation, closed help details, image references, AI prompts, and scaled recipe targets. No real-browser, iPad or live deployment test.

---
# CookBox v1.23 TEST

Icon-only correction based on v1.22 TEST. The owner confirmed design #2 from the 15 December 2026 app icon selection: the luminous lime-green stylised CB plate, fork and knife on a dark-green background. The original approved image is `image-gen-2(5).png` (Library ID `libfile_35799095ecf08191a342f72f3472c1b6`). Use this artwork for future releases, not a substitute design. Both icon PNGs are direct crops/resizes of that original, trimming only the outer mock-up margin; no redesign. Keep the manifest filenames, start URL, storage key and schema identical. The versioned Apple touch icon, favicon and service worker cache have been updated. All v1.22 recipes and other functionality remain unchanged.

Recovery: if adding CookBox again from Safari results in a separate local database, keep the original installed shortcut and external backups. In the new shortcut choose Backup & Recovery > Import Complete App Data, select the latest complete JSON backup from the old app, check the preview counts and date, export the required pre-restore safety copy and verify it before replacing the new shortcut's data. The import replaces local records; it does not merge databases. Verify recipes, saved batches, tasting notes and ingredient prices after restore, and refresh to seed missing built-in recipes if the backup predates v1.22. Export a fresh complete backup after verification. The app cannot automatically merge or recover data from a different iPad Home Screen web-app instance.

Upload the unopened ZIP via the same GitHub workflow once your data recovery is verified. Refresh in your existing working app and check 1.23 TEST before considering a new Home Screen shortcut. iPadOS may retain an existing icon, so the correct icon on-device is not guaranteed without reinstalling a shortcut; do not delete an old shortcut before verifying data and a fresh backup. No direct iPad testing or deployment performed.

---
# CookBox v1.22 TEST

Based on the saved v1.21 TEST package. Includes the same storage key, schema, manifest identity, start URL and existing recipe records. Export Complete App Data first; upload the unopened version-named ZIP using your existing workflow, then Refresh inside CookBox and check the version in the header.

## Bread & dough
Three untested Reference recipes from the 18 December bread discussion: Mini Baguettes (3 pieces), Dinner Rolls (8 pieces), and Focaccia (8 pieces from one tray). Reference means ready to prepare, not an approved/recorded trial. In Recipe Book choose Bread & dough, adjust desired portions (one portion = one piece), and start guided preparation or add to the cart. In Develop, load a new trial or create the next version for refinement. Base quantities: 500 g flour with 330 g water (baguettes/rolls) or 400 g water (focaccia), 5 g instant yeast and 10 g salt; optional 10 g oil in the basic dough, 30 g oil in focaccia. Water and optional oil are explicitly identified; planned shopping/cost quantities include them, so check pantry supplies and remove unused ingredients when adapting. Recipe cost depends on catalogue prices. No measured results fabricated. The new recipes seed once; they do not overwrite previously saved versions. The original green/gold chef-hat CB PNGs remain unchanged.

## iPad icon
The Apple touch icon and favicon now have the v=122 reference; service worker shell cache revised, manifest icon filenames and app identity unchanged. Installed iPad Home Screen icons may remain cached independently of app updates. After exporting and verifying a Complete App Data backup in Files/iCloud Drive, update via Refresh. If necessary, open the existing live app URL in Safari, tap Share > Add to Home Screen (Open as Web App), tap Add. If possible retain the original shortcut until the new one has the correct icon and your data is confirmed, restoring the backup if needed. Do not clear Safari website data or delete your only app shortcut without a verified external backup. Device-specific icon refresh cannot be guaranteed. No live iPad deployment performed. JavaScript syntax checks and simulated-storage/DOM tests passed for v1.21 to v1.22 migration, preservation of existing recipe IDs, draft notes and catalogue prices, duplicate prevention, backup validation, recipe scaling, guide metadata, shopping cart and trial scaling. Local Chromium binary was unavailable, so no real-browser UI or iPad test was performed.

---
# CookBox v1.21 TEST

Based on v1.20 TEST, retaining the same app identity, storage key and schema. Export Complete App Data before deployment. Upload the **unopened CookBox-v1.21-TEST.zip** via the existing workflow, then use Refresh in CookBox. Do not uninstall or clear website data. iOS can retain a cached home screen icon; the new files are included, but icon refresh depends on the device.

## New in v1.21
- 22 original draft pasta/sauce formulations: nine sauces, seafood marinara, seven mac & cheese variants, three lasagnas including zucchini sheets, and two component sauce drafts. Four portions by default for meals; components use estimated grams. No approved trials or shelf-life claims. The lasagna shopping lists use planned raw component ingredients (not a request to buy prepared sauces); component versions are fixed in the draft and not dynamically linked.
- Develop > WILD Pasta sauces / WILD Pasta bakes > Add Recipe to Cart. Scale desired portions in Shopping Cart, consolidate by department, copy or share. Volume, count and grams stay distinct. Prepared-only weights are minimums; buy extra for trim and drained foods. Price coverage can be incomplete. Pantry water is described in the cooking method instead of added for purchase.
- Provisional Evergreen formulation (100 g kale, 200 g cucumber, 15 g lime, 4 g mint) is only seeded if no existing WILD Evergreen recipe name exists. User's complete backup not supplied; existing local data is retained.
- Count, gross, prepared order in both development and trial cards. Tighter spacing while retaining large fonts, zoom and touch controls. Save & start trial prompts before replacing current draft.
- Live juice volume estimate uses measured single-ingredient, matching preparation actual yields when available, otherwise explicit provisional ingredient extraction factors. Unrecognised inputs or incomplete prepared weights suppress the guess. New copies can accept the estimate; ranges are heuristic, not validated or measured. Actual trials remain separate.
- New chef-hat CB icon (192/512 PNG), cache revision.
- Receipt prices: Products > Import receipt prices. Upload reviewed JSON or paste it; preview then apply. Format: {"format":"cookbox-receipt-v1","supplier":"Example store","date":"2026-12-18","items":[{"name":"Full cream milk","price":60,"quantity":1,"unit":"L","note":"Example only"}]}. Units kg/g/L/mL/item. Item names match the shared ingredient catalogue. Receipt source and previous price preserved; full receipt import included in backup; duplicate imports blocked. Planned recipe volume costs use mL/L prices without guessing density. Batch costs still require a compatible measured ingredient quantity; no automatic receipt OCR inside the app. Never use example prices as real prices.
- Culinary references: Serious Eats, https://www.seriouseats.com/essential-italian-pasta-sauces and https://www.seriouseats.com/the-right-way-to-sauce-pasta ; RecipeTin Eats, https://www.recipetineats.com/baked-mac-and-cheese/ and https://www.recipetineats.com/tuna-mornay-casserole-pasta-bake/ ; safe temperature guidance https://www.foodsafety.gov/food-safety-charts/safe-minimum-internal-temperatures. Original formulations are starting points, not tested published recipes.

---
# CookBox v1.20 TEST

Based on the exact saved v1.19 TEST. Same app identity, storage key and schema. Back up Complete App Data before updating. Upload the unopened `CookBox-v1.20-TEST.zip` using your existing GitHub deployment workflow; refresh and confirm 1.20 TEST. Do not uninstall or clear website data.

## New in 1.20 — Independent recipe branching

- **Copy as new recipe** is available on every Development recipe version and every expanded Recipe Book entry. Copy starts a new independent Draft V1 with a new recipe ID and family ID. The copied draft uses the source recipe's original formulation (not the current Desired Yield scaling); rename it and edit the planned ingredients.
- Copy records source recipe ID, family, name, version and copy timestamp. The origin is displayed in the new draft and subsequent versions. Original recipe versions, trials, saved draft batches, taste notes/profiles, approved measurements, pulp baselines and cart records are not cloned or modified. The copy can be saved without changing the source. Future versions and approvals follow the new family only.
- Ingredients, recipe quantities/units, preparation notes, equipment and written method are copied. The source yield becomes a planned, unmeasured reference. The copy does not inherit approval, product/menu code, rich guided-step media, commercial variants or validated claims. Review the copied method and any embedded old recipe references before cooking or approving.
- New copies must have a distinct recipe name, start as Draft V1, and can be assigned an optional unique menu code. The source's menu code is not inferred for copies even when the name shares the WILD range. Subsequent versions retain the copy's origin. New branch records are included in Complete App Data without a schema/key change.

## New in 1.20 — Ingredient editing and safety

- Every new recipe or version has separate ingredient cards: direct ingredient name, prepared and whole grams, plus expandable item count, recipe quantity, unit, preparation method, note and optional flag. Food recipe quantity fields are expanded by default. Add or remove with buttons. The advanced text list remains for bulk pasting; explicitly apply/reset changed text before saving.
- Compare the copy with its source: added, removed and changed ingredients are listed live. Source details remain for reference. Numeric and duplicate name/version validations apply; duplicate menu codes across recipe families are blocked. Save is confirmed only after verified app-storage persistence; cancel leaves the recipe unchanged.
- Guard against unintentionally leaving/replacing an open recipe editor. Recipe Development locates the newly saved recipe by name; if Ingredient Finder hides it, clear the filter. Next-version yields are marked as planned references rather than inherited actual measurements.
- JavaScript syntax checks, exact simulated-storage/DOM-handler tests for independent branching, validation, source preservation, follow-up version, food quantities, bulk paste, cancel and backup compatibility. The Chromium executable was unavailable here: no real-browser visual/runtime test, iPad test or live GitHub deployment was performed. TEST build; verify on your device before production use.

---
# CookBox v1.19 TEST

Based on v1.18 TEST. Same storage key; back up Complete App Data before deployment. Upload the six runtime files to the same GitHub Pages root. Refresh in CookBox and verify 1.19 TEST.

- Chef Papa Originals: Thai Beef Salad V1, historical reference, serves 4–6 (5 reference portions); original quantities and 8 guided steps. No fake trial.
- Compact Recipe Book details: yield, ingredient list, cost and full method collapsible; taste notes and AI production export; juice labels at bottom.
- Guided mode with Back/Next, spoken Repeat, pause/resume, original salad images, in-app countdown. Native iOS Voice Control may use visible controls or numbered overlay. No guaranteed Siri command or background timer alerts.
- Food recipes use servings when recorded. Scale from Book then Adjust to create a new draft. Edit quantity/unit plus measured grams/count fields; preserve original. Unknown quantities remain unknown.
- AI prompts exported as JSON or copied; no automatic media generation. Other recipes use existing method text split into steps, review before use.
- Non-juice recipes do not receive WILD juice labels. Print recipe from Book; actual AirPrint/NIIMBOT operation not verified.

# Papa Golf CookBox — 1.18 TEST

Built on the exact 1.17 TEST release, preserving its recipe accordion, rollback without retrial, product labels, shopping cart and paired yield buttons. Existing schema and localStorage key `cookbox-recipe-lab-v1` are unchanged. Existing records are not deliberately rewritten; new features add optional fields to the same data object.

## Update safely

1. In the currently installed CookBox, go to Backup → Export Complete App Data. Save the JSON in Files / iCloud Drive; verify that it exists. Keep it until testing is complete.
2. Upload the unopened `CookBox-v1.18-TEST.zip` using the existing GitHub deployment workflow, as for earlier releases. The ZIP has a single version-named enclosing folder containing exactly the six runtime files.
3. Use the CookBox Refresh button once deployment has completed; confirm `1.18 TEST` in the header. Keep the existing origin / URL / installed Home Screen app. Do not clear website data or uninstall the app. If the old service worker remains, close and reopen CookBox, then use Refresh again.
4. Verify your saved trials, participants and recipe book before starting production. If data appears missing, stop and retain the old backup. Import only after reviewing the restore preview; it replaces app data.

## New in 1.18 — Quick Taste Feedback & label profile

- Open Quick Taste Feedback in any expanded Recipe Book recipe or Batch Entry (shortcut near the top of Batch Entry). Enter/dictate a note, select description, adjustment or both, optionally enter a participant, then Save Taste Feedback. Each note has a timestamp, recipe/version and batch ID where applicable. Saving a note does not save or modify the measured trial itself. Notes are retained in related-version history, including notes attached to a source trial; an abandoned draft may still have feedback associated with its recipe and draft ID.
- Local keyword hints identify some common taste adjustment phrases for review, not automatic changes or AI predictions. Free-text feedback, historical trial measurements, numeric panel results and approved profiles are available through Review / share feedback with ChatGPT (copy or JSON export). The existing batch JSON handoff also includes related notes and profiles. No automatic upload or AI service is built in.
- In the Recipe Book, enter a short consumer Taste Profile (up to 100 characters) and explicitly approve it. Profile approval applies only to that recipe version; new versions do not automatically inherit it. Raw feedback is never included in the product label. An approved recipe's 60 × 40 mm label includes the profile if the checkbox is selected; untick it if space is limited. The existing WILD artwork, ingredients, claims, code/version, bottle volume and production date are retained. If text cannot fit, image/print export is blocked rather than silently dropping ingredients or the profile. Review actual printed legibility.
- Notes and profiles are included in Complete App Data backups under optional fields `quickTasteNotes` and `tasteProfiles`. Schema and storage key remain unchanged. Old backups without these fields remain valid.
- Chromium simulated-storage tests: note saving from book and batch, local sourness hint, approved profile preview and checkbox, analysis payload, unchanged existing recipe/batch/draft records, persisted metadata, legacy backup validation and version isolation. Real iPad, actual user data, GitHub deployment, sharing and printer output remain untested.

## New in 1.17 — Learned gross weight

Enter prepared grams first. CookBox automatically estimates gross grams from weight-weighted actual saved measurements for the same ingredient and matching preparation method. A single sample is provisional. Leave method blank for the same preparation as historical unlabelled trials, or enter a consistent method name when different. Edit the gross field to record a real weight, use estimate to switch back, or confirm weighed if the actual reading equals the estimate. Saved estimates are separate from measured gross, retain source IDs and sample counts, and never train the recovery model. Historical records remain unchanged; CSV exports include separate estimate columns. No reference is invented for unmatched ingredients. Gross estimates can feed costing but actual measured recovery stays separate.

## New in 1.16 — Ingredient Finder and default Desired Yield

- Open Ingredient Finder in Recipe Book, Recipe Development or Batch Entry. Choose **What can I make?** to require every listed required ingredient to be available, or **Must contain selected ingredients** to require every selected ingredient in the recipe regardless of its other ingredients. Off (or no selected ingredients) displays all recipes. Explicit optional flags are respected; ingredients without such flags are treated as required. Search matches exact canonical ingredient names (case and whitespace normalized), not synonyms or substitutions.
- Search the catalogue, tick ingredients, remove individual selections or clear. Each mode remembers its own selection and the active mode on this device, across screens and reloads. The count shows matching recipe versions. Almost Matches is a separate collapsed section in availability mode, listing recipes missing one or two ingredients. The filter does not track stock weights, alter saved recipe versions, modify trials or discard the current draft. The batch template selector disables New batch until a matching template is chosen.
- Volume-based recipes now start at 500 ml (0.5 L) in the Recipe Book and newly created trials; Reset Desired Yield returns to 500 ml. Existing trial measurement fields and saved/unfinished scale plans are retained. New trial yield controls have adjacent plus/minus pairs and a litres entry field. For liquid trials without a reliable reference volume, 500 ml is a planning target only until the user enters a base yield; no unsupported scaling is performed. Book recipes with no reliable yield cannot be scaled. Non-volume recipes retain their original units and base quantity. Book yield changes are retained in memory for the session.
- The original recipe proportions, trial records and feedback are unchanged. Ingredient Finder preferences are local to the device (not included in the Complete App Data export).
- Tested using headless Chromium with representative synthetic recipes and upgrade data; physical iPad and live GitHub deployment require verification.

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

## v1.17 TEST — Desired Yield controls

- Minus and plus controls are adjacent in three matching increment rows on the left. Desired Yield input and live output are on the right, including narrow phone layouts. Existing increments, limits, direct entry, recipe scaling, reset and cart logic are unchanged.
- Retains the v1.14 collapsed Recipe Book and recipe revision workflow. No changes to saved data schema or localStorage keys.
