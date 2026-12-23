# AGENTS.md

Repo guide for AI agents working in `timetable2025`.

## Start Here

Read in this order:

1. `README.md`
2. `AGENTS.md`
3. `docs/TIMETABLE_DATA.md`
4. The live file you plan to edit

If documentation disagrees with the implementation, trust the implementation and fix the docs.

<!-- BEGIN:dev-workflow -->
## Default development workflow (owner, 23 December 2026)

The owner's default for all his software is **Discover → Build → Prove → Release and improve**. The full
method lives in one place, his Notion page [AI Software Development Workflow](https://app.notion.com/p/43db9c8fd93181e9ae32dc5a7791b6fe)
(private). Read it when you can reach it; if you can't, say so in one line and follow this summary.
Where the two differ, the rules in this repository win.

- **Discover.** Find the real problem before the asked-for solution, and say so when there is a better one. For a
  meaningful feature compare a simple, a balanced and an ambitious option, recommend one, and write down what
  success and failure look like. Don't widen the approved scope silently.
- **Build.** Reproduce a bug before fixing its root cause. Make the smallest complete change, with its tests and its
  loading, empty, error and recovery states. Decide routine, reversible things yourself.
- **Prove.** Have a reviewer with fresh context check a meaningful change against the original request and the actual
  diff, then fix and recheck. Record each check as passed, failed, blocked or not run. Never call an unrun check
  passed, and say so when no independent review was possible.
- **Release and improve.** Follow this repository's release rules. Check the live result only where that is allowed.
  Turn a repeated mistake into a test or a rule.
- **Scale it to the risk.** Cosmetic: light. Normal: all four steps. Major: more research, a prototype, a separate
  evaluation. Money, personal data, sign-in, permissions and database migrations: the strictest checks here, and the
  owner's authorisation where these rules ask for it.
- **Report** meaningful work briefly: what changed and why this way, improvements noticed, what was independently
  reviewed, checks that passed, what is unverified, ready to merge or not, ready to roll out or not, live status, and
  the next best improvement.

**In this repository:** the checks are under "Validation Commands". Staging comes before
live, and "Critical Facts" always apply.
<!-- END:dev-workflow -->

## What This Repo Is

- Static PWA
- Vanilla JavaScript and CSS
- No framework, no server, no runtime build step
- The UI is a port of the **VPPS Mobile Timetable** design canvas: one 430px shell, five views (Home, Today, Classes, Teachers, Substitutes), EN/HI, light/dark
- Shift timings and substitution plans sync to Neon Postgres straight from the browser. There is still no server: `scripts/sync.js` posts to Neon's SQL-over-HTTP endpoint. It is optional and best-effort — the app is fully usable without it

## Source Of Truth

### Runtime

- `index.html`: markup shell only — header, empty `<main>`, bottom nav, script tags, pre-paint theme script
- `scripts/config.sample.js`: template for the database credential. Copy to `scripts/config.local.js`, which is **gitignored**
- `scripts/data.js`: `rawData`, bell schedule, subject categories, parser (`window.VPPSData`)
- `scripts/i18n.js`: EN/HI dictionaries and day/class translation (`window.I18n`)
- `scripts/substitution.js`: substitution matching, shift timings, plan storage (`window.SubstitutionEngine`)
- `scripts/sync.js`: Neon SQL-over-HTTP client for shifts and plans (`window.VPPSSync`)
- `scripts/app.js`: state, view renderers, event handling
- `styles/app.css`: the whole design system
- `sw.js`: cache names, precache list, offline behaviour

Scripts load in dependency order: `config.local.js` (optional) → `data.js` → `i18n.js` → `substitution.js` → `sync.js` → `app.js`.

### Documentation

- `README.md`: repo overview, architecture, workflows
- `docs/TIMETABLE_DATA.md`: timetable format and safe editing rules
- `docs/guides/SUBSTITUTION_ENGINE.md`: ranking tiers, shifts, coverage states, editing
- `docs/guides/BACKEND_SYNC.md`: the Neon tables, sync behaviour, retention
- `docs/guides/DEPLOYMENT.md`: the two hosted sites and how to ship to them
- `docs/guides/SERVICE_WORKER_TESTING.md`: service worker workflow
- `tests/README.md`: validation entry point

### Reference-only material

- `docs/sources/`: source PDFs for timetable content
- `tools/one-off/`: historical helper scripts and patch artifact

Do not edit `docs/sources/` or `tools/one-off/` unless the task is explicitly about archival material.

## Critical Facts

### 1. Timetable data lives in `scripts/data.js`, not `index.html`

Search for `const rawData`. It moved out of `index.html` when the app was rebuilt to the design.

The current data model (Timetable 2026–27, **v11**) is `Period 1` through `Period 8` — no `Assembly` column. Each class row is 1 class column + 8 slots = 9 CSV columns.

Cells are `Subject (Teacher)` or `Subject (A / B / …)`. `Free` still parses but v11 uses it nowhere: all 768 cells are taught.

A multi-teacher cell is one of two different things, and `parseTimetable` tells them apart by arithmetic — the subject splitting into as many parts as there are teachers:

| Cell | Kind | If one teacher is away |
| --- | --- | --- |
| `ELGA (Bindu / Anita / Rashmita / Kusum / Ravina)` | co-taught block, `shared: true` | the rest absorb it, no vacancy |
| `Biology / Maths (Hemlata / Prateek)` | parallel elective, `parallel: true` | real cover needed — the other teacher has their own cohort |

Do not collapse that distinction back into "more than one teacher means shared". It is why 26 cells a week get a substitute at all.

### 2. Service worker versioning is mandatory for cached runtime assets

If you change any cached runtime asset, bump both values in `sw.js`:

- `CACHE_NAME`
- `STATIC_CACHE_NAME`

This applies to `index.html`, `sw.js`, `manifest.webmanifest`, `scripts/*`, `styles/app.css`, and `icons/icon-512.png`. It does not apply to documentation-only changes.

A stale service worker is the single most common reason a local change "does not appear". Unregister it in DevTools → Application before concluding the code is wrong.

### 3. Every user-facing string needs both languages

New copy goes in **both** the `en` and `hi` blocks of `scripts/i18n.js`. `tests/substitution-engine.test.js` asserts that the two dictionaries expose identical key sets, so a one-sided addition fails the test.

Day names and class names are translated by `I18n.dayLabel()` and `I18n.classLabel()`, not by dictionary key.

### 4. Teacher and substitution views are derived data

Changing any `Subject (Teacher)` cell affects the class view, the teacher view, free-teacher lists, and the substitution planner. Treat teacher names as identifiers, not cosmetic labels.

### 5. There is no feature-flag system any more

The old `feat_*` flags went away with `perf.js`, `ui.js`, `a11y.js`, and `colors.js`. `localStorage` holds preferences and saved state:

| Key | Holds |
| --- | --- |
| `vppsm_theme` | light/dark |
| `vppsm_me` | the teacher profile on this phone |
| `vppsm_role` | `teacher` or `admin` — admin defaults to the table views |
| `vppsm_grid` | which of the four views are in table/week mode |
| `vppsm_shifts` | this device's copy of the shift timings, as `{ policyVersion, shifts }` |
| `vppsm_adminopen` | whether the admin drawer on the Substitutes view is open |
| `vppsm_cls`, `vppsm_tsel` | last selected class and teacher |
| `vpps-language` | EN/HI |
| `vpps-substitution-plans-v1` | date-keyed substitution plans |

### 6. Substitution ranking is tiered, and the tiers are load-bearing

Cover is ranked by how useful it is to the class, familiarity first: `class_subject` → `class` → `exact` → `approved` → `related` → `general` → `last_resort` → `reserve`. Fatigue, repetition and history reorder candidates *within* a tier and can never cross one — tier bases are spaced further apart than twice the modifier clamp, and `Engine.tierDominates()` plus a test hold that line.

The last two tiers rank a person, not a match, and neither climbs: `reserve` is admin staff (§10), `last_resort` is the four duty-holders the free-teacher chart stars (§10a). A duty-holder who teaches the very class and subject still ranks `last_resort` — the star protects coordinator time, it does not describe qualifications.

All weights live in the `WEIGHTS` object in `scripts/substitution.js`. Change policy there rather than adding arithmetic at a call site, and keep `MODIFIER_CAP < TIER_GAP / 2` or the ordering guarantee silently disappears.

### 7. A shift is not an absence

An absence is one day. A **shift** is a teacher's standing working window, and the whole app respects it: the planner will not give someone cover duty before they arrive, the free-teacher lists exclude them, and the teacher views read "Off shift" rather than "Free period".

Anjana is part-time: **Periods 5–8 only**, and she is the only one — every other teacher works the full day. Enforcement runs through `isAvailableByPolicy` via `Engine.shiftsToPolicyOverrides()` — do not add a second code path for it.

Her shift is **availability, not teaching load**. The timetable gives her P6–P8, but she is in the building from P5, which is exactly what makes P5 a period she can be asked to cover. The test suite therefore asserts containment, not equality: she may never be timetabled outside the window she is present for, so a future revision that moves her still fails a test.

**A change to `DEFAULT_SHIFTS` must bump `Engine.SHIFT_POLICY_VERSION` in the same commit.** The stored copy in `localStorage` and in `teacher_shifts` beats the shipped default on every load — it has to, or the admin shift editor would not survive a refresh — so without the bump a new default reaches no device that has ever run the app. The version makes a stale stored set give way exactly once. See `docs/guides/SUBSTITUTION_ENGINE.md`.

### 7a. An absence carries the periods it applies to

`state.absences` is `{ teacher: [periodIndex, ...] }` — the periods that teacher is **away** for on `state.subsDay`. A whole day is every period. There is no separate list of names: `absentNames()` derives it, and `isAwayAt(teacher, index)` is the question every caller actually asks.

The engine takes any of three shapes through `absentTeachers` and normalises them with `Engine.normalizeAbsences()`: a bare list of names (whole day, the original shape), a map of names to period lists, or `{ teacher, periods }` objects. **A bare name still means the whole day**, which is what keeps saved plans, the `absences` database column and any older build working.

Half days touch four things and nothing else:

- `buildPlan` creates a vacancy only where the teacher both teaches and is away, and asks the same question of the other teachers in a co-taught cell.
- `candidateForTeacher` blocks `absent` per period, not per day.
- `getLoadFacts` measures the day a teacher is actually in school for (`dayLength`) — shift and absence both shrink it — so `full_day` stops claiming somebody would lose a free period they were never going to have.
- `autoCoverAllowance` caps flow capacity at free periods minus one, so several automatic covers cannot together do what one was refused for.

Do not reach for `shiftsToPolicyOverrides` to express a half day. A shift is every day and lives in `teacher_shifts`; an absence is one date and is thrown away with the plan. Collapsing them would make it impossible to plan a half day for a part-time teacher, which is precisely the case the school has.

The plan payload carries **both** `absent` (names) and `absencePeriods` (windows), and `substitution_plans` has a column for each. Keep writing both: the names column is what an older build reads, and reading it alone yields a whole-day absence — an over-statement of the cover needed, which is the safe direction.

### 8. There are two deployed sites, and localhost is not the live one

`vpps-timetable.web.app` is what the staff read; `vpps-timetable-test.web.app` is staging. `scripts/config.local.js` picks its database from the hostname, so localhost and any `-test` host write to `neondb_test` and never to `neondb`. Do not "simplify" that away: before it existed, local testing put fictional absences into the live plan.

The credential file is gitignored, so a fresh clone cannot deploy a working build — copy `scripts/config.sample.js` first. Ship to staging and exercise it there before the live target. See `docs/guides/DEPLOYMENT.md`.

### 9. Two caching layers, and both must let a deploy through

Firebase Hosting's default `max-age=3600` plus a precaching service worker once meant a deploy reached nobody: the browser held the old `app.js`, `cache.addAll` precached that stale copy, and the cache-first worker then served it forever. `firebase.json` now sends `no-cache` for js/css/html, and `sw.js` precaches with `fetch(asset, { cache: 'reload' })`. Do not revert either.

The signature of this failure is that `curl` sees the new file and the browser does not. Suspect it before suspecting the code.

### 10. `teacherNames` is teaching staff; `coverPool` is everyone

`db.teacherNames` is derived from timetable cells, so it is exactly the people who teach. The three admin staff are declared in `RESERVE_STAFF` (`scripts/data.js`) and reach the planner through `db.coverPool` only.

Keeping them out of `teacherNames` is what keeps them out of the Teachers view, the free-teacher lists, the shift editor, the absence chips and the fairness ledger — all of which read that list — without a special case in any of them. Do not "tidy" the two lists into one.

They are never auto-assigned **and never suggested**. The suggestion filter is the load-bearing half: a reserve profile has no timetable, so it reads as free in every period and would be proposed the moment every teacher is blocked.

### 10a. Duty-holders are teaching staff who rank last, not reserve staff

The free-teacher chart stars four names — Hemlata, Rashmita, Nidhika, Nathulal — with "use them for cover only if no one else is free". They are declared in `DUTY_STAFF` (`scripts/data.js`) and reach the engine as `dutyStaff`.

Do not model them like reserve staff. They **stay in `teacherNames`**: they teach full timetables and belong in every view. The only thing the star changes is ranking — tier `last_resort`, never auto-assigned, **but still suggested**. Filtering them out of suggestions the way reserve staff are filtered would turn "only if no one else is free" into "never", and leave a class sitting self study while a teacher was free.

### 11. A combined period is one slot with several names

One teacher can hold several sections at once: 11 Science, Commerce and Arts sit together for Hindi and English, 11/12 Commerce joins Arts for Economics — 40 period-instances a week. Nothing marks this in `rawData`; it falls out of the same teacher, subject and period appearing in more than one class row.

`buildTeacherMap` keeps it as **one** slot — one room needs one cover teacher — and lists the others in `alsoClassNames`. Everything user-facing renders it through `slotClassLabel()` in `scripts/app.js`, and `substitutionOverlay()` indexes `byClass` for every section, so all three class timetables show the arrangement. Reach for `slotClassLabel(slot)` rather than `classLabel(slot.className)` whenever you are labelling a period a teacher is teaching.

This is unrelated to the merge in §12 below: a merge is a choice the coordinator makes on the day, a combined period is how the school already timetables the senior school.

### 12. A merge is offered, never taken

`Engine.chooseMergeHost` proposes sending a stranded class next door, within one grade. A host is available for essentially every period, so applying merges automatically would disrupt a lesson constantly — it stays a suggestion.

Both classes must show it. The teacher views gate duty on `slot ? null : subForTeacher(...)`, which by construction never fires for a host, who already has a class that period; their own period record carries the merge instead.

### 13. Uncovered periods are self study, not a gap

When nobody is free the period reads **Self Study**, styled neutrally, marked 📖 in the shared message. It is an outcome, not an unresolved hole, and the red state is reserved for a period the coordinator deliberately held. Do not reintroduce "No one free" as an outcome.

### 14. Print/PDF export and the free-teacher finder were removed

The design has no place for them. Do not reintroduce them without an explicit request.

### 14a. The phone is the primary device, and two rules follow from it

**The swap sheet is anchored to the bottom of the screen.** It used to render in the page flow above the plan, so tapping a period in the seventh row of a long day opened a panel that was already scrolled off the top — and the tap was also what re-rendered the page, so there was no way back to it. `renderSlotEditor` emits a `.sheet` with a scrim, rendered last in `renderSubs`. Do not put it back in flow.

**Settings do not go above the task.** The shift editor and the fairness ledger open the Substitutes view for an admin, and together they are a full screen of panel — nineteen chips belonging to something touched a few times a year — before the day picker and the absence chips. They live in `renderAdminDrawer()` at the foot of the view, collapsed, remembered in `vppsm_adminopen`. The sync pill moved to the plan summary, because whether the plan saved is about the plan, not about shift timings; on staging that pill is the only warning that this is not the live plan, so it must stay somewhere always visible.

Related: `render()` restores both scroll positions, `tick()` only redraws when the minute actually turns, and `--header-h` is measured on every render because anything sticky has to clear a header whose height changes with the notch inset and with Hindi.

### 15. Every grid runs periods along the top

All four tables — Today, Class week, Teacher week and the substitution plan — put
`P1`–`P8` across the column headers and the varying thing (class, day, absent teacher) down
the rows. This matches the school's own printed timetables, which are laid out the same way,
so staff read one orientation everywhere.

The two week grids used to be transposed, with periods down the side. If you are adding a
grid, use `gridPeriodHead()` for the column headers and pass `beforeBreak` to `gridCell()` so
the lunch gap draws as a vertical rule; the row label is `gridDayRowLabel()` or a plain
`<th scope="row" class="grid__rowlabel">`. The day column is sticky, so eight periods can
scroll under it on a phone.

## Safe Edit Workflow

### Timetable change

1. Locate the correct day and class row in `rawData` in `scripts/data.js`.
2. Preserve the CSV shape and `Subject (Teacher)` formatting.
3. Verify the affected class, teacher, and day views.
4. Bump the service worker version.

### UI change

1. Layout and copy: `scripts/app.js`. Tokens and component styling: `styles/app.css`.
2. Add any new string to both dictionaries in `scripts/i18n.js`.
3. Verify in the browser, in both languages and both themes.
4. Bump the service worker version.

### Docs-only change

Update the doc. No service worker bump needed.

## Validation Commands

```powershell
npx http-server . -p 8080 -c-1
node --test tests/substitution-engine.test.js
node --check scripts/app.js
node build-report.js
firebase deploy --only hosting:test --project schoolfeespro
git diff --stat
```

Minimum expectations:

- inspect the exact view you changed
- run the substitution test after any `i18n.js` or `substitution.js` edit
- regenerate the build report after meaningful runtime edits
- deploy to staging and exercise it there before the live site

## Fast Code Navigation

```powershell
rg -n "const rawData|const PERIODS|function parseTimetable" scripts/data.js
rg -n "function render|const ACTIONS|const state" scripts/app.js
rg -n "function buildPlan|shareText|showToast" scripts/app.js
rg -n "CACHE_NAME|STATIC_CACHE_NAME|CORE_ASSETS" sw.js
rg -n "dictionaries|dayLabel|classLabel" scripts/i18n.js
```

## Files Most Agents Actually Need

- `README.md`
- `AGENTS.md`
- `scripts/app.js`
- `scripts/data.js`
- `styles/app.css`
- `sw.js`
- `docs/TIMETABLE_DATA.md`

## Common Mistakes

- Looking for `rawData` or the view renderers in `index.html` — they live in `scripts/`.
- Forgetting to bump `sw.js` cache versions, then debugging a cached old file.
- Adding a string to `en` but not `hi`, which fails the parity test.
- Hand-tuning colours or radii in `styles/app.css` instead of keeping them aligned with the design canvas.
- Treating `docs/sources/` PDFs as runtime assets.
- Editing `tools/one-off/` helper scripts as if they are part of the product.

## Current Repo Organization

- Root: runtime entry point and primary docs
- `scripts/`, `styles/`: the runtime app
- `docs/`: curated documentation, reports, and source reference material
- `tests/`: script-based and manual validation
- `tools/one-off/`: historical helper artifacts

Keep new runtime files near the existing runtime structure. Do not put one-off migration scripts back in the repo root.
