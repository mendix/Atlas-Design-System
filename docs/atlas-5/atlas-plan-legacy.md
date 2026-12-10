# Atlas plan: Atlas Legacy module

Plan of the Atlas 5 epic WC-3701 (overview: [README.md](README.md)). Status: **revision proposed, waiting for sign-off**.
Written 24-11-2026, after the WC-3573 spike and a design review of its outcome. Revised 10-12-2026, after a review
discussion of the stack.

## Read this first: the revision of 10-12-2026

The review discussion of 10-12-2026 kept the goal of this plan and changed when and how we get there. This section
says what changed and lists what has to be settled. The decisions further down are the version of 24-11-2026; the rows
that change carry a pointer to the item below that changes them. After sign-off, the decision table is rewritten and the
child stories (#41 to #45) are updated.

### The goal, in one picture

Atlas Core 5 is thin. Atlas Legacy brings back the Atlas 4 look on top of it. We want to test both apps, now:

| App                           | Styling                                                                | Tested against                 |
| ----------------------------- | ---------------------------------------------------------------------- | ------------------------------ |
| **Atlas Core only**           | Structure Mendix needs (reset, scroll container, layouts) and `--mx-*` | New baselines, reviewed by eye |
| **Atlas Core + Atlas Legacy** | The Atlas 4 look, the same as Atlas Core 4.6.0                         | The existing 4.6.0 baselines   |

### What goes where

| Part                                                                                     | Today on the stack                     | After the revision                      |
| ---------------------------------------------------------------------------------------- | -------------------------------------- | --------------------------------------- |
| Bootstrap, MxUI (`core/_legacy/`)                                                        | Both: original in Core, copy in Legacy | Legacy only                             |
| Atlas 4 look of the layouts                                                              | Legacy (WC-3706)                       | Legacy (no change)                      |
| Atlas 4 look of the widgets and helpers (`core/widgets/`, `core/helpers/`, `core/base/`) | Core                                   | Legacy (S4)                             |
| 4.x CSS variables (`themes/_theme-default.scss`, 407 names)                              | Core                                   | Legacy (S2)                             |
| Sass theme support (`_css-variables-mappings.scss`, `$use-css-variables`)                | Core                                   | Legacy (S3)                             |
| Sass names (`_variables.scss`)                                                           | Core                                   | Core, as a file with no CSS output (S3) |
| `$exclude-*` switches                                                                    | Core                                   | Legacy (S1)                             |
| Semantic tokens (`--mx-*`), structure, scroll container, glyphicons, design properties   | Core                                   | Core (no change)                        |
| Atlas Web Content building blocks on `--mx-*`                                            | Atlas Web Content (WC-3707)            | Atlas Web Content (no change)           |
| `Atlas_Legacy` in this app                                                               | Marketplace module, before Core        | UI resources module, after Core (S5)    |

### What changes against the version of 24-11-2026

| Was                                                                 | Becomes                                                        | Decision |
| ------------------------------------------------------------------- | -------------------------------------------------------------- | -------- |
| Copy into Legacy now, delete from Core at 5.0.0                     | Move: what goes to Legacy leaves Core in the same story        | 6, 8, 18 |
| Core 5 keeps a `$exclude-*` switch per area. Legacy has no switches | Core has no switches. The switches live in Legacy              | 9        |
| Component tokens (`--btn-*`, `--form-*`) stay in Core on `--mx-*`   | All 4.x names, component tokens included, go to Legacy         | 11       |
| Sass themes: open, maybe loud errors in Core                        | Sass theme support lives in Legacy. Core does not check        | 15       |
| One test mode: Core with the legacy excluded, plus Legacy           | Two: Core only, and Core + Legacy                              | 19       |
| Legacy compiles before Core (Marketplace module stopgap)            | Legacy is a normal UI resources module and compiles after Core | Open 3   |

Nothing changes for Atlas Core 4.x users: 4.x releases come from `mendix/atlas` `main`, this stack is the 5.0.0 work
(see [README.md](README.md), "Source of truth").

### To settle before sign-off

Each item has a proposal. Agree, or pick another option.

| #   | Question                                                                                                                                                                                                 | Options                                                                                                                                                                                                 | Proposal                                                                                                                                                                                                  |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| S1  | Which switches does Legacy have, and with which names?                                                                                                                                                   | A: the 4.x names, one per area Legacy styles, `$exclude-bootstrap` and `$exclude-mxui` included. B: new names. C: none, install it or not                                                               | A. An upgraded app keeps its `theme/web/exclusion-variables.scss` and it keeps working. Legacy reads that file itself, not Core's defaults (decision 5)                                                   |
| S1a | `$exclude-glyphicon` (decision 13): glyphicons stay in Core. Does their switch stay?                                                                                                                     | A: Core keeps this one switch. B: no switch, glyphicons always on                                                                                                                                       | A. Glyphicons are a platform feature, and an app that does not use them can still drop them                                                                                                               |
| S1b | A design system on Core only cannot switch off Core's neutral styling. Accepted?                                                                                                                         | A: yes, it overrides. B: keep a few Core switches after all                                                                                                                                             | A. Core is small enough to override. This is the reason decision 9 had, it no longer holds                                                                                                                |
| S2  | Which "widget tokens" move to Legacy?                                                                                                                                                                    | A: all of `_theme-default.scss` (4.x names, component tokens included). B: the 4.x base names only, component tokens stay in Core on `--mx-*`                                                           | A. Core's own styles then read `--mx-*` only. A theme that sets `--btn-*` needs Legacy. Changes rule 8 of [atlas-plan-tokens.md](atlas-plan-tokens.md) (#42). The `--mx-*` tokens themselves stay in Core |
| S3  | `_variables.scss` cannot move: every app's `theme/web/custom-variables.scss` and WorkflowCommons import it by path, Data Widgets and the Feedback module read Atlas Sass names (see "Facts we build on") | A: Core keeps it, Sass names only, no CSS output. B: move it to Legacy and break those modules on Core only                                                                                             | A. The mapping to CSS variables (`legacy-variables()`) and `$use-css-variables` move to Legacy. Core keeps the file until those modules stop reading it                                                   |
| S4  | The Atlas 4 look of the widgets is still in Core (76 files read 4.x names). How does it leave?                                                                                                           | A: one story moves it to Legacy verbatim. Core keeps structure only, its widgets look bare until the neutral styling follows per area. B: per area, move and add neutral styling together (work step 4) | A. Both apps are testable after one story. The neutral styling per area (decision 3) follows as before, with Core only as its own baseline                                                                |
| S5  | `Atlas_Legacy` in this app                                                                                                                                                                               | A: UI resources module, not Marketplace, like `Atlas_Core` here. Compiles after Core by the theme module order. B: keep the stopgap                                                                     | A. Only works once S4 is done: before that, Legacy's Bootstrap after Core overrides Core's Atlas 4 rules. So S4 and S5 land in the same story                                                             |
| S6  | A Sass-themed app on Core only: its Sass values do nothing, without an error                                                                                                                             | A: accepted, release notes and migration guide say "Sass theme: install Legacy". B: Core warns when a Sass value differs from its default                                                               | A. Core cannot see that Legacy is installed (open question 1), so any check in Core would fire on Legacy apps too                                                                                         |
| S7  | Tests                                                                                                                                                                                                    | Core + Legacy against the 4.6.0 baselines (as now). Core only: new baselines, recorded after S4, updated per area                                                                                       | As listed. The e2e script of `mendix/atlas#380` changes: no `Atlas_Legacy.mpk` import, no exclusion patch                                                                                                 |

### Sign-off

-   [ ] S1 to S7 agreed, or changed in this PR
-   [ ] The rows of "What goes where" are right

After sign-off: the decision table and "Work, in order" are rewritten here, and the child stories change as follows.

| Story   | PR  | Change after sign-off                                                                                                                                                                                                                                |
| ------- | --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| WC-3702 | #41 | Delete `core/_legacy/` from Core. Move the switches, `_theme-default.scss`, the mappings and the widget look to Legacy (S1 to S4). Module flags (S5). Revert the exclusion patch in `theme/web/exclusion-variables.scss`. May split into two stories |
| WC-3704 | #42 | Rule 8 and 9 and "How Atlas Legacy maps the 4.x names" follow S2                                                                                                                                                                                     |
| WC-3705 | #43 | The "Switch" column says which Legacy switch, or none (S1)                                                                                                                                                                                           |
| WC-3706 | #44 | Rebase. The layout switches move to Legacy (S1)                                                                                                                                                                                                      |
| WC-3707 | #45 | Rebase. Check that Web Content reads no 4.x name                                                                                                                                                                                                     |
| -       | -   | `mendix/atlas#379` and `#380`: build and e2e follow S5 and S7                                                                                                                                                                                        |

The child PRs wait in draft until this PR is signed off.

## Why

Atlas Core 5 becomes a thin, neutral fallback: the structure Mendix needs plus minimal styling on semantic tokens, so
an app can put its own design system on top. Everything that only exists to make apps look like Atlas 4 leaves Atlas
Core. It goes to a new module, **Atlas Legacy**. An existing app that upgrades to Atlas Core 5 and wants to keep its
look installs Atlas Legacy.

Atlas Legacy replaces the earlier plan to flip `$exclude-bootstrap` and `$exclude-mxui` in 5.0.0 and delete the files one
major later (the plan of 13-10-2026, which stays in `mendix/atlas` on `atlas/themis`).

|               | Name                                          |
| ------------- | --------------------------------------------- |
| Mendix module | `Atlas_Legacy`                                |
| Styles        | `packages/atlas/src/themesource/atlas_legacy` |
| Build package | `packages/atlas-legacy`                       |

## Decisions

| #   | Decision                                                                                                                                                                                                                                                                                                      | Why                                                                                                                                                                                      |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Atlas Legacy always runs on top of Atlas Core 5. It never replaces it                                                                                                                                                                                                                                         | It restores a look on top of the thin core. The mandatory parts (reset, scroll container structure) stay in core and are not duplicated                                                  |
| 2   | Legacy is decided by the look rule: whatever only exists to keep the Atlas 4 look. Test for a doubtful case: would a new app on a neutral design system miss it?                                                                                                                                              | An origin rule ("everything from Bootstrap") would keep the Atlas 4 look in core under a new name                                                                                        |
| 3   | Atlas Core keeps minimal neutral styling for the widgets built into Studio Pro. Their Atlas 4 look goes to Atlas Legacy. When core widgets become pluggable, the neutral layer moves to the core widgets module                                                                                               | Without it, a new app on Atlas Core 5 needs Atlas Legacy to be usable                                                                                                                    |
| 4   | The layouts (`Atlas_Default`, `Atlas_TopBar`, `Atlas_SideBar`) stay in Atlas Core with their names. Their structure stays in core, their look moves to Atlas Legacy                                                                                                                                           | Pages reference layouts by name. Moving them means a model migration in every app                                                                                                        |
| 5   | Atlas Legacy owns all the Sass it needs. It never reads Atlas Core's Sass variables, mixins or switches                                                                                                                                                                                                       | Atlas Core 5 removes those, which is exactly when Atlas Legacy has to work                                                                                                               |
| 6   | Copy now, delete at 5.0.0. Atlas Legacy gets copies of the legacy rules slice by slice. Atlas Core 4.x keeps the originals behind its `$exclude-*` switches **Revision: S1, S4**                                                                                                                              | Every slice can be tested against the real Atlas 4 look before 5.0.0 depends on it. Nothing changes for 4.x users                                                                        |
| 7   | Atlas Legacy is not released before 5.0.0. Version 1.0 ships with Atlas Core 5.0.0                                                                                                                                                                                                                            | In 4.x it would duplicate the rules Atlas Core still emits                                                                                                                               |
| 8   | Atlas Legacy replaces the escape hatch. Atlas Core 5.0.0 deletes `core/_legacy/` and the `$exclude-bootstrap` and `$exclude-mxui` switches **Revision: S1, S4**                                                                                                                                               | One way back, not two. Atlas Core is thin from 5.0.0 on                                                                                                                                  |
| 9   | Atlas Core 5 keeps a `$exclude-*` switch for each area that stays in core. Switches whose content moved to Atlas Legacy are removed **Revision: S1**                                                                                                                                                          | A design system can switch off core's neutral styling per widget instead of overriding it                                                                                                |
| 10  | Design properties stay in Atlas Core, on semantic tokens. Atlas Legacy carries the Atlas 4 token values and the few design properties that no semantic token can express                                                                                                                                      | A design property is neutral when it styles with a semantic token: "Background: Primary" means whatever the design system calls primary. Existing pages keep all their design properties |
| 11  | Atlas Core owns the semantic token layer, with new neutral names chosen for its future consumers (pluggable widgets, core widgets module). Atlas Legacy maps the 4.x names onto them. A separate tokens module can be split off later **Revision: S2**                                                        | The names become a public contract once widgets read them. Splitting a module later is easy, renaming tokens is not                                                                      |
| 12  | Atlas Web Content owns its styling on the semantic tokens, including the Bootstrap rules its building blocks set (`alert-*`, `breadcrumb`, ...)                                                                                                                                                               | New apps start from building blocks. They must not need Atlas Legacy. Same rule as for pluggable widgets: a module owns the styling its markup needs                                     |
| 13  | Glyphicons and the Atlas icon collections stay in Atlas Core. Glyphicons keep `$exclude-glyphicon`                                                                                                                                                                                                            | Studio Pro offers glyphicons in every icon picker. They are a platform feature, not the Atlas look                                                                                       |
| 14  | Structural Bootstrap class names stay supported in Atlas Core, on tokens: grid (`row`, `col-*`, `container`), text alignment and text colors, `hidden-*`, `visible-*`, `pull-*`, `clearfix`, `center-block`. Look classes go to Atlas Legacy: `alert-*`, `label-*`, `badge`, `panel`, `well`, button variants | A grid that silently stops being a grid is worse than a color change. Look classes are what a design system replaces                                                                     |
| 15  | Atlas Legacy keeps Sass themes working, with no end date. A Sass-themed app upgrades by installing Atlas Legacy **Revision: S3, S6**                                                                                                                                                                          | Sass themes are the most common existing setup                                                                                                                                           |
| 16  | The WC-3573 spike PR (#366) is closed. Its findings that still hold are below                                                                                                                                                                                                                                 | It built a standalone layout shell, which decision 1 rules out                                                                                                                           |
| 17  | This plan is reviewed on `atlas/themis` and moves to `main` once agreed                                                                                                                                                                                                                                       | The plan owner reviews it where the plan lives                                                                                                                                           |
| 18  | Order of work: copy into Atlas Legacy, then the semantic token layer, then making Atlas Core neutral **Revision: S4**                                                                                                                                                                                         | The copy needs nothing else and gives the regression test early. The token names need review time                                                                                        |
| 19  | Regression test: the existing e2e suite in `packages/atlas/e2e`, run in a second mode (Atlas Core with the legacy excluded, plus Atlas Legacy) against the same 4.6.0 baselines as full Atlas Core **Revision: S7**                                                                                           | Atlas Legacy is correct when it cannot be told apart from Atlas 4                                                                                                                        |

Follows from the decisions:

-   `_mxui.scss` splits like Bootstrap: structural rules (scroll container, dialog positioning, client defaults) stay in Atlas Core, the look goes to Atlas Legacy.
-   Functional snippets stay in Atlas Core: language selector, feedback, `AppInfo`.
-   Atlas Legacy 1.0 has no switches of its own: install it or not. **Revision: S1**
-   Atlas Legacy is a styles-only module. Its only possible model content is a `design-properties.json` for the Atlas-only design properties (decision 10).
-   The WC-3573 question "how it works with and without atlas" now means: Atlas Core with its legacy parts excluded, plus Atlas Legacy, looks the same as full Atlas Core.

## Open

| #   | Question                                                                                            | Note                                                                                                                                                                                                                                                                                                                                                                       |
| --- | --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Sass themes and Atlas Legacy (decision 15) against loud errors in Atlas Core **Revision: S3, S6**   | Atlas Core compiles first and stops with `@error` when a theme sets a Sass value. It cannot see that Atlas Legacy is installed (decision 5 works in one direction only). Options: an explicit theme setting that tells core to skip the check, or no loud errors at all. Also: Sass variables only cover the 4.x names, so a Sass theme cannot style anything added in 5.x |
| 2   | The semantic token names                                                                            | Public contract. Review with the widget teams before Atlas Core is moved onto them                                                                                                                                                                                                                                                                                         |
| 3   | Module order **Revision: S5**                                                                       | Atlas Legacy must compile after Atlas Core, so that equal-specificity rules resolve to Atlas Legacy. Check how Studio Pro orders theme modules                                                                                                                                                                                                                             |
| 4   | Installing Atlas Legacy in the Atlas-Design-System project for the e2e mode **Done in WC-3702, S5** | The model lives in that repository, not here                                                                                                                                                                                                                                                                                                                               |

## Work, in order

1. **Atlas Legacy skeleton and copy.** Module folders and build package. Copy `core/_legacy/bootstrap/` and the look part of `_mxui.scss` verbatim, on Atlas Legacy's own Sass. Test: Atlas Core with `$exclude-bootstrap` and `$exclude-mxui` set to `true`, plus Atlas Legacy, matches full Atlas Core.
2. **e2e legacy mode.** The second mode of decision 19, added to the nightly run.
3. **Semantic token layer.** Names, mapping of the 4.x names (in Atlas Legacy), review.
4. **Atlas Core neutral, per area.** Layouts, then buttons, forms and tables, then the remaining built-in widgets, then pop-ups and dialogs. Each area: its look is copied to Atlas Legacy, core keeps structure and neutral styling on tokens, the e2e legacy mode stays green.
5. **Classify the design properties and the Bootstrap class names** (decisions 10 and 14). Needed before step 4 reaches helpers and widgets.
6. **Atlas Web Content on tokens** (decision 12).
7. **5.0.0.** Atlas Core deletes `core/_legacy/` and the moved switches. Atlas Legacy 1.0 is released. Release notes say which apps need it.

## Facts we build on

Measured on 13-10-2026 on branch `atlas-core/neutral-theme` of `mendix/atlas`, on `web-widgets`, and on the modules
installed in this app. Kept from the earlier plan, which stays in `mendix/atlas` on `atlas/themis`.

1. **`_variables.scss` cannot be moved or deleted.** Every app imports it from `theme/web/custom-variables.scss`
   (`@import "../../themesource/atlas_core/web/variables"`), and WorkflowCommons imports it by path. Removing it breaks
   theme compilation in every app.
2. **Other modules read Atlas Sass names.** WorkflowCommons (33 uses), the Feedback module (35 uses, with Sass arithmetic
   such as `$spacing-small * 2`), Data Widgets (its own `variables.scss`, 3 Sass color functions on Sass variables), and
   `carousel-web`, `timeline-web`, `rich-text-web`, `datagrid-web`, `calendar-web`, `accordion-web` in `web-widgets`.
3. **Sass names give Atlas 4 values even with CSS variables on.** `$brand-primary` is the literal `#264ae5`. A module that
   uses it stays blue in an app with another brand color.
4. **The exclusion switches are already in use.** `$exclude-bootstrap` and `$exclude-mxui` can be set to `true` today, and
   some projects do. Anything emitted "only when the switch is `true`" changes those projects.
5. **The release copies files but does not delete them.** A file removed from `mendix/atlas` stays in the module package
   until it is also removed from this app.
6. **Sizes.** Bootstrap 3.3.4 (`core/_legacy/bootstrap/`): 7,400 lines, about 166 KB of the 659 KB compiled CSS. MxUI
   (`core/_legacy/_mxui.scss`): 3,375 lines, about 75 KB, 403 of its 607 rules style Dojo widgets.
   `themes/_theme-default.scss`: 407 CSS variables. `_css-variables-mappings.scss`: 391 mappings from Sass variables.

## Findings from the WC-3573 spike that still hold

Tested on 10-11-2026 in a Mendix 11.12.2 project with Atlas Core 4.6.0, Playwright at 1366×768 and 375×812.

-   **The layouts need little from the legacy files.** With `$exclude-bootstrap` and `$exclude-mxui` set to `true`, the regions of all three layout types measured the same as with both files on, as long as these rules exist (in the spike a separate module supplied them; in Atlas Core 5 they belong in core): `box-sizing: border-box`, `html`/`body`/`#content`/`#root` at full height without margin, `.mx-page` at full width and height, `img { vertical-align: middle }`, and a list reset for `.mx-navbar ul.nav` and `.mx-navigationtree ul`. The compiled theme went from 734 KB to 493 KB.
-   **The scroll container structure is CSS in Atlas Core, not in the client.** The React client renders the layout regions but ships no CSS for them (`core/widgets/_scroll-container-react.scss`). Without it the regions do not lay out at all. It is mandatory for Atlas Core 5.
-   **Bootstrap's `.navbar-brand` (float, fixed height, padding) shapes the layouts.** With Bootstrap on, it floats the sidebar logo beside the menu unless a rule resets it. Atlas Core's layouts must not rely on it once Bootstrap leaves.
-   **The layout class sits on the `.mx-page` element itself.** `.mx-page:has(.layout-x)` does not match it; use `.mx-page.layout-x` or both.
-   **A top region's Size does not reach CSS.** The client sets `--sidebar-size` on side regions only. A top bar's height comes from CSS (`--topbar-minimalheight`).
-   **Model dependencies hide where `DESCRIBE` does not show them.** Sidebar toggle buttons carried Atlas Core icons and design properties that only `mxcli bson dump` showed. Check with the raw model when a module must not depend on another.
