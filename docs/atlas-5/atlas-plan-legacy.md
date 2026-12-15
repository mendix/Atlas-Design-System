# Atlas plan: Atlas Legacy module

Plan of the Atlas 5 epic WC-3701 (overview: [README.md](README.md)). Status: **decided, being implemented**. Written
24-11-2026, after the WC-3573 spike and a design review of its outcome. Revised 10-12-2026 after a review discussion of
the stack, signed off 14-12-2026: run the plan, see the result, tweak from there.

## The goal: two apps we can test

Atlas Core 5 is thin. Atlas Legacy brings back the Atlas 4 look on top of it.

| App                           | Styling                                                                        | Tested against                             |
| ----------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------ |
| **Atlas Core only**           | The structure Mendix needs: reset, grid, scroll container, glyphicons, layouts | New screenshots, approved by a person once |
| **Atlas Core + Atlas Legacy** | The Atlas 4 look, the same as Atlas Core 4.6.0                                 | The existing 4.6.0 screenshots             |

## What goes where

| Part                                                                                          | Atlas Core 5                                            | Atlas Legacy                        |
| --------------------------------------------------------------------------------------------- | ------------------------------------------------------- | ----------------------------------- |
| Bootstrap 3.3.4 and MxUI                                                                      | The structural rules only (decisions 1, 13, 14)         | All of it, verbatim                 |
| Look of the widgets, helpers and base styles (`core/widgets/`, `core/helpers/`, `core/base/`) | -                                                       | All of it, verbatim                 |
| Look of the layouts                                                                           | Structure, neutral (WC-3706)                            | The Atlas 4 look                    |
| 4.x CSS variables (`themes/_theme-default.scss`, 407 names, component tokens included)        | -                                                       | All of them                         |
| Sass theme support (`_css-variables-mappings.scss`, `$use-css-variables`)                     | -                                                       | All of it                           |
| Sass names (`_variables.scss`)                                                                | Kept for modules and themes that read it, no CSS output | Its own copy                        |
| `$exclude-*` switches                                                                         | `$exclude-glyphicon` only                               | All the others, with the 4.x names  |
| Semantic tokens (`--mx-*`), scroll container, glyphicons, design properties                   | Yes                                                     | Maps the `--mx-*` tokens to Atlas 4 |
| Building blocks                                                                               | In Atlas Web Content, on `--mx-*` (decision 12)         | -                                   |

In this app `Atlas_Legacy` is a UI resources module like `Atlas_Core`, so Studio Pro compiles it after Atlas Core (the
theme module order is empty, so the order is alphabetical).

## The revision of 10-12-2026

What the review discussion changed, as signed off. Each item can be tweaked once the result can be seen.

| #   | Decided                                                                                                                                                                                                      |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| S1  | The switches move to Atlas Legacy with their 4.x names, `$exclude-bootstrap` and `$exclude-mxui` included. Legacy reads `theme/web/exclusion-variables.scss` itself, so an upgraded app keeps its exclusions |
| S1a | `$exclude-glyphicon` stays in Atlas Core, the one switch it keeps (decision 13)                                                                                                                              |
| S1b | A design system on Atlas Core only cannot switch off Core's styling. It overrides it                                                                                                                         |
| S2  | All of `_theme-default.scss` moves to Atlas Legacy, component tokens included. Atlas Core reads `--mx-*` only. The `--mx-*` tokens stay in Core                                                              |
| S3  | `_variables.scss` stays in Atlas Core (see "Facts we build on", point 1). The mapping to CSS variables and `$use-css-variables` move to Atlas Legacy                                                         |
| S4  | One story (WC-3702) moves the Atlas 4 look of the widgets to Atlas Legacy, verbatim. The neutral styling per area follows (decision 3)                                                                       |
| S5  | `Atlas_Legacy` is a UI resources module, not a Marketplace module, and compiles after Atlas Core. Done in the same story as S4                                                                               |
| S6  | A Sass-themed app on Atlas Core only gets no error. Release notes and the migration guide say: Sass theme, install Atlas Legacy                                                                              |
| S7  | Core + Legacy is tested against the 4.6.0 screenshots, Core only against new ones. The e2e script of `mendix/atlas#380` changes: no `Atlas_Legacy.mpk` import, no exclusion patch                            |

## Why

Atlas Core 5 becomes a thin, neutral fallback: the structure Mendix needs plus minimal styling on semantic tokens, so
an app can put its own design system on top. Everything that only exists to make apps look like Atlas 4 leaves Atlas
Core. It goes to a new module, **Atlas Legacy**. An existing app that upgrades to Atlas Core 5 and wants to keep its
look installs Atlas Legacy.

Atlas Legacy replaces the earlier plan to flip `$exclude-bootstrap` and `$exclude-mxui` in 5.0.0 and delete the files one
major later (the plan of 13-10-2026, which stays in `mendix/atlas` on `atlas/themis`). Until 5.0.0 the work is in this
repository ([README.md](README.md), "Source of truth"), so Atlas Core 4.x releases are not affected.

|               | Name                       |
| ------------- | -------------------------- |
| Mendix module | `Atlas_Legacy`             |
| Styles        | `themesource/atlas_legacy` |
| Build package | `packages/atlas-legacy`    |

## Decisions

| #   | Decision                                                                                                                                                                                                                                                                                                      | Why                                                                                                                                                                                      |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Atlas Legacy always runs on top of Atlas Core 5. It never replaces it                                                                                                                                                                                                                                         | It restores a look on top of the thin core. The mandatory parts (reset, scroll container structure) stay in core and are not duplicated                                                  |
| 2   | Legacy is decided by the look rule: whatever only exists to keep the Atlas 4 look. Test for a doubtful case: would a new app on a neutral design system miss it?                                                                                                                                              | An origin rule ("everything from Bootstrap") would keep the Atlas 4 look in core under a new name                                                                                        |
| 3   | Atlas Core keeps minimal neutral styling for the widgets built into Studio Pro. Their Atlas 4 look goes to Atlas Legacy. When core widgets become pluggable, the neutral layer moves to the core widgets module                                                                                               | Without it, a new app on Atlas Core 5 needs Atlas Legacy to be usable                                                                                                                    |
| 4   | The layouts (`Atlas_Default`, `Atlas_TopBar`, `Atlas_SideBar`) stay in Atlas Core with their names. Their structure stays in core, their look moves to Atlas Legacy                                                                                                                                           | Pages reference layouts by name. Moving them means a model migration in every app                                                                                                        |
| 5   | Atlas Legacy owns all the Sass it needs. It never reads Atlas Core's Sass variables, mixins or switches                                                                                                                                                                                                       | Atlas Core 5 removes those, which is exactly when Atlas Legacy has to work                                                                                                               |
| 6   | Move, do not copy. What goes to Atlas Legacy leaves Atlas Core in the same story                                                                                                                                                                                                                              | Both apps can be tested from the first story on. Atlas Core 4.x releases come from `mendix/atlas` and do not change                                                                      |
| 7   | Atlas Legacy is not released before 5.0.0. Version 1.0 ships with Atlas Core 5.0.0                                                                                                                                                                                                                            | In 4.x it would duplicate the rules Atlas Core still emits                                                                                                                               |
| 8   | Atlas Legacy replaces the escape hatch. Atlas Core deletes `core/_legacy/` in WC-3702 and keeps only the structural Bootstrap rules                                                                                                                                                                           | One way back, not two. Atlas Core is thin from the first story on                                                                                                                        |
| 9   | Atlas Core has no `$exclude-*` switches, except `$exclude-glyphicon`. Atlas Legacy has the others, with their 4.x names                                                                                                                                                                                       | Atlas Core is small enough to override. An upgraded app keeps its `exclusion-variables.scss`, Legacy reads it                                                                            |
| 10  | Design properties stay in Atlas Core, on semantic tokens. Atlas Legacy carries the Atlas 4 token values and the few design properties that no semantic token can express                                                                                                                                      | A design property is neutral when it styles with a semantic token: "Background: Primary" means whatever the design system calls primary. Existing pages keep all their design properties |
| 11  | Atlas Core owns the semantic token layer, with new neutral names chosen for its future consumers (pluggable widgets, core widgets module). All 4.x names live in Atlas Legacy, component tokens included. A separate tokens module can be split off later                                                     | The names become a public contract once widgets read them. Splitting a module later is easy, renaming tokens is not                                                                      |
| 12  | Atlas Web Content owns its styling on the semantic tokens, including the Bootstrap rules its building blocks set (`alert-*`, `breadcrumb`, ...)                                                                                                                                                               | New apps start from building blocks. They must not need Atlas Legacy. Same rule as for pluggable widgets: a module owns the styling its markup needs                                     |
| 13  | Glyphicons and the Atlas icon collections stay in Atlas Core. Glyphicons keep `$exclude-glyphicon`                                                                                                                                                                                                            | Studio Pro offers glyphicons in every icon picker. They are a platform feature, not the Atlas look                                                                                       |
| 14  | Structural Bootstrap class names stay supported in Atlas Core, on tokens: grid (`row`, `col-*`, `container`), text alignment and text colors, `hidden-*`, `visible-*`, `pull-*`, `clearfix`, `center-block`. Look classes go to Atlas Legacy: `alert-*`, `label-*`, `badge`, `panel`, `well`, button variants | A grid that silently stops being a grid is worse than a color change. Look classes are what a design system replaces                                                                     |
| 15  | Atlas Legacy keeps Sass themes working, with no end date: it owns the mapping and `$use-css-variables`. Atlas Core does not check for Sass values                                                                                                                                                             | Sass themes are the most common existing setup. Atlas Core cannot see that Atlas Legacy is installed, so a check in Core would fire on Legacy apps too                                   |
| 16  | The WC-3573 spike PR (#366) is closed. Its findings that still hold are below                                                                                                                                                                                                                                 | It built a standalone layout shell, which decision 1 rules out                                                                                                                           |
| 17  | This plan is reviewed on `atlas/themis` and moves to `main` once agreed                                                                                                                                                                                                                                       | The plan owner reviews it where the plan lives                                                                                                                                           |
| 18  | Order of work: move the Atlas 4 look into Atlas Legacy, then the semantic token layer, then neutral styling in Atlas Core per area                                                                                                                                                                            | Moving gives both apps and the regression test early. The token names need review time                                                                                                   |
| 19  | Regression test: the e2e suite in `packages/atlas/e2e` runs Core + Legacy against the 4.6.0 baselines, and Core only against its own baselines                                                                                                                                                                | Atlas Legacy is correct when it cannot be told apart from Atlas 4. Core only shows what a new app starts from                                                                            |

Follows from the decisions:

-   `_mxui.scss` splits like Bootstrap: structural rules (scroll container, dialog positioning, client defaults) stay in Atlas Core, the look goes to Atlas Legacy.
-   Functional snippets stay in Atlas Core: language selector, feedback, `AppInfo`.
-   Atlas Legacy has the `$exclude-*` switches of the Atlas 4 look (decision 9).
-   Atlas Legacy is a styles-only module. Its only possible model content is a `design-properties.json` for the Atlas-only design properties (decision 10).
-   The WC-3573 question "how it works with and without atlas" now means: Atlas Core + Atlas Legacy looks the same as Atlas Core 4.6.0, and Atlas Core only is a usable, unstyled app.

## Open

| #   | Question                                                     | Note                                                                                                                                    |
| --- | ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| 2   | The semantic token names                                     | Public contract. Review with the widget teams before Atlas Core is moved onto them                                                      |
| 5   | Text colors of Bootstrap (`text-primary`, ...) in Atlas Core | Decision 14 keeps them in Core on tokens. Core only has no tokens for them yet, so WC-3702 leaves them in Atlas Legacy                  |
| 6   | Modules that import Atlas Core files by path                 | `Atlas_DesignSystem` (this app) imported `core/base/card`, now in Atlas Legacy. Marketplace modules may do the same: check before 5.0.0 |

Questions 1 (Sass themes), 3 (module order) and 4 (Atlas Legacy in this app) are answered by S3, S6 and S5.

## Work, in order

1. **Move the Atlas 4 look into Atlas Legacy** (WC-3702). Bootstrap, MxUI, the look of the widgets, helpers and base
   styles, the 4.x CSS variables, the Sass mapping and the switches. Atlas Core keeps the structure. `Atlas_Legacy`
   becomes a UI resources module. Test: Core + Legacy compiles to the same rules as Atlas Core 4.6.0, Core only compiles.
2. **e2e both modes** (WC-3703, `mendix/atlas#380`). Core + Legacy against the 4.6.0 baselines, Core only against new
   ones, in the nightly run.
3. **Semantic token layer** (WC-3704). Names, mapping of the 4.x names in Atlas Legacy, review.
4. **Classify the design properties and the Bootstrap class names** (WC-3705, decisions 10 and 14).
5. **Atlas Core neutral, per area.** Layouts first (WC-3706), then buttons, forms and tables, then the remaining
   built-in widgets, then pop-ups and dialogs. Each area: neutral styling on `--mx-*` in Atlas Core, the Core only
   baselines are updated, Core + Legacy stays the same as 4.6.0.
6. **Atlas Web Content on tokens** (WC-3707, decision 12).
7. **5.0.0.** Atlas Legacy 1.0 is released with Atlas Core 5.0.0. Release notes say which apps need it.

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
