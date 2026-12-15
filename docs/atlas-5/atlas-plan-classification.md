# Atlas plan: classify the design properties and the Bootstrap class names

Part of the Atlas 5 epic WC-3701: step 4 of "Work, in order" in [Atlas Legacy](atlas-plan-legacy.md).
Status: proposal for review, nothing implemented. Written 30-11-2026 for WC-3705 (epic WC-3701).

> **Since WC-3702.** This classification was written against Atlas Core 4.x. WC-3702 moved the Atlas 4 look of the
> widgets, helpers and base styles to Atlas Legacy verbatim, with the switches (Atlas Legacy plan, S1 and S4). Read the
> columns as follows: **Styled in** names the file as it was in `atlas_core/web/core/`, now in `atlas_legacy/web/core/`.
> **Switch** is now Atlas Legacy's switch of the same name; Atlas Core keeps only `$exclude-glyphicon`. A **Core** or
> **Core + Legacy** verdict means Atlas Core gets neutral styling for it in step 5; until then an app on Atlas Core only gets no styling for it.
> The `@extend` findings below no longer apply to Legacy: its widget files are in one module with Bootstrap again.
> **Widget move** means a pluggable widget takes over its styling from Atlas Core (phase 7 of the earlier plan of
> 13-10-2026, kept in `mendix/atlas` on `atlas/themis`). The earlier Bootstrap plan is kept there too.

## Why

Step 5 of the Atlas Legacy plan makes Atlas Core neutral, area by area. Before it reaches the helpers and the widgets,
every design property and every Bootstrap class name needs a verdict: it stays in Atlas Core on semantic tokens, it
moves to Atlas Legacy, or it leaves Atlas Core with a pluggable widget (widget move) or with Atlas Web Content.

The rules come from the Atlas Legacy decisions:

| Decision | Rule used here                                                                                                       |
| -------- | -------------------------------------------------------------------------------------------------------------------- |
| 2        | The look rule: Legacy is what only keeps the Atlas 4 look. Test: would a new app on a neutral design system miss it? |
| 10       | A design property stays in core on semantic tokens. It moves to Legacy only if no semantic token can express it      |
| 12       | Atlas Web Content owns the styling its building blocks need, including the Bootstrap rules they set                  |
| 13       | Glyphicons stay in core                                                                                              |
| 14       | Structural Bootstrap names stay in core on tokens. Look names go to Legacy                                           |

Token names are the ones proposed in [atlas-plan-tokens.md](atlas-plan-tokens.md) (WC-3704, under review). This plan
changes no styles and no `design-properties.json`.

## Scope

| In                                                                                        | Out                                         |
| ----------------------------------------------------------------------------------------- | ------------------------------------------- |
| All 122 entries of `atlas_core/web/design-properties.json` (33 widget types)              | Moving any rule (Atlas Legacy plan, step 5) |
| Bootstrap class names: the crawl, the model scan, `design-properties.json`, Atlas's files | Native mobile design properties             |
| Building-block usage in `atlas_web_content/web`                                           | Component token names (`--btn-*`, ...)      |

## Summary

| Verdict                                      | Design property entries | Notes                                                                |
| -------------------------------------------- | ----------------------- | -------------------------------------------------------------------- |
| Core, on semantic tokens                     | 90                      | Everything on built-in widgets, except the two splits below          |
| Core, with the Atlas 4 extra moved to Legacy | 5                       | Spacing (3 entries): per-device steps. Shadow (2): border and margin |
| Pluggable widget (widget move)               | 27                      | 12 widget types. Switch "Device style" has an Atlas-only option      |
| Moves to Legacy as a whole                   | 0                       | Every design property can be expressed in the tokens                 |

| Verdict                        | Bootstrap names                                                                                         |
| ------------------------------ | ------------------------------------------------------------------------------------------------------- |
| Core, structural               | Grid, containers, text alignment and colors, visibility, floats, image shapes, glyphicons               |
| Core, built-in widget          | Names the client renders for built-in widgets: `btn`, `form-*`, `nav-*`, `navbar-*`, `table`, `modal-*` |
| Core, set by a design property | `label-*`, `btn-{role}`, `btn-sm`, `btn-lg`, `table-bordered`, `img-*` (borderline, see question 1)     |
| Atlas Web Content              | `alert`, `alert-*`, `breadcrumb`                                                                        |
| Pluggable widget (widget move) | `badge`, `progress*`, `pagination`                                                                      |
| Atlas Legacy                   | Everything else: `panel`, `well`, `jumbotron`, `list-group`, `media`, `carousel`, `input-group`, ...    |

Findings that need work before step 5, in short:

-   `col-xs-*` and the column offsets exist only in `core/_legacy/bootstrap/_bootstrap-rtl.scss`. Core must adopt them.
-   Form orientation and Label width `@extend` Bootstrap's `.form-horizontal` and the layout grid's `.col-*`. The
    extend breaks once Bootstrap is in another module (WC-3702 finding 2).
-   Four design property options style nothing today (list in "Broken in 4.x").
-   Atlas Web Content's `_alert.scss` has no `.alert-info`, the most used alert class in the model (11 uses).

## 1. Design properties

Columns:

-   **Sets**: the class (or `property = variable`) per option. `{role}` is primary, secondary, success, warning, danger.
-   **Styled in**: file under `atlas_core/web/core/`. "Bootstrap" means `core/_legacy/bootstrap/` also styles the name.
-   **Switch**: the `$exclude-*` switch that removes that styling today . "none" means the value is applied inline or the rule is always emitted.
-   **Verdict**: Core, Core + Legacy (split), Legacy, Widget (widget move).

### Page (`FormBase`)

| Property         | Sets                                                | Styled in                                                        | Switch                                   | Verdict | Tokens                               |
| ---------------- | --------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------- | ------- | ------------------------------------ |
| Screen width     | `--max-screen-width` = `--screen-{xxl,xl,lg,md,sm}` | `widgets/_layout-grid.scss`                                      | `$exclude-layout-grid`                   | Core    | `--mx-breakpoint-{2xl,xl,lg,md,sm}`  |
| Default item gap | `--gutter-size` = `--spacing-{small,medium,large}`  | `base/_flex.scss`, `_layout-grid.scss`, list view, template grid | several                                  | Core    | `--mx-space-{sm,md,lg}`              |
| Form orientation | `page-form-vertical`, `page-form-horizontal`        | `widgets/_input.scss`, `@extend .form-horizontal` (Bootstrap)    | `$exclude-input`, `$exclude-bootstrap`   | Core    | Structural. Form tokens (`--form-*`) |
| Label width      | `form-label-width-1` to `-11`                       | `widgets/_input.scss`, `@extend .col-{bp}-N` (layout grid)       | `$exclude-input`, `$exclude-layout-grid` | Core    | Structural                           |

### All widgets (`Widget`) and layout grid rows and columns

| Property   | Sets                                                                                   | Styled in                                         | Switch                    | Verdict       | Tokens                        |
| ---------- | -------------------------------------------------------------------------------------- | ------------------------------------------------- | ------------------------- | ------------- | ----------------------------- |
| Spacing    | `spacing-{outer,inner}-{top,right,bottom,left}` with `-none`, (S), `-medium`, `-large` | `base/_spacing.scss`, `base/mixins/_spacing.scss` | `$exclude-spacing`        | Core + Legacy | `--mx-space-{none,sm,md,lg}`  |
| Align self | `pull-left`, `pull-right`                                                              | `helpers/_helper-classes.scss`, Bootstrap         | `$exclude-helper-classes` | Core          | Structural                    |
| Hide on    | `hide-phone`, `hide-tablet`, `hide-desktop`                                            | `helpers/_helper-classes.scss`                    | `$exclude-helper-classes` | Core          | Structural (Sass breakpoints) |

Spacing: M and L use `get-responsive-spacing-*`, which picks `--t-spacing-*` and `--m-spacing-*` per device. The tokens
plan drops the per-device copies. Core 5 applies one value per step; Legacy keeps the responsive mixins.

### Container (`DivContainer`); layout grid column (`LayoutGridColumn`) where marked ¹

| Property                       | Sets                                                                                             | Styled in                      | Switch                        | Verdict       | Tokens                                                                                                            |
| ------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------ | ----------------------------- | ------------- | ----------------------------------------------------------------------------------------------------------------- |
| Flex container ¹               | `flex-row`, `flex-column`                                                                        | `base/_flex.scss`              | `$exclude-flex`               | Core          | Structural                                                                                                        |
| Item gap ¹                     | `--flex-gap` = `--none`, `--spacing-{small,medium,large}`                                        | `base/_flex.scss`              | `$exclude-flex`               | Core          | `--mx-space-{none,sm,md,lg}`                                                                                      |
| Align items X, Align items Y ¹ | `align-x-*`, `align-y-*` (6 each)                                                                | `base/_flex.scss`              | `$exclude-flex`               | Core          | Structural                                                                                                        |
| Grow / shrink items ¹          | `flex-items-{grow,shrink,auto,fixed}`                                                            | `base/_flex.scss`              | `$exclude-flex`               | Core          | Structural                                                                                                        |
| Grow / shrink (self)           | `flex` = `--flex-grow`, `--flex-shrink`, `--none`, `--flex-1` to `-12`                           | inline; values in `_flex.scss` | `$exclude-flex` (values gone) | Core          | Fixed values, not tokens                                                                                          |
| Default item size ¹            | `flex-width flex-items-{small,medium,large}`                                                     | `base/_flex.scss`              | `$exclude-flex`               | Core          | Structural                                                                                                        |
| Preferred size (self)          | `flex-width flex-{small,medium,large}`                                                           | `base/_flex.scss`              | `$exclude-flex`               | Core          | Structural                                                                                                        |
| Disable row wrap ¹             | `flex-nowrap`                                                                                    | `base/_flex.scss`              | `$exclude-flex`               | Core          | Structural                                                                                                        |
| Card style ¹                   | `card`                                                                                           | `base/_card.scss`, layout grid | `$exclude-card`               | Core          | `--card-*` on `--mx-color-surface`, `--mx-color-border`, `--mx-radius-default`, `--mx-shadow-sm`, `--mx-space-md` |
| Background color               | `background-main`, `background-secondary`, `background-{primary,default,success,warning,danger}` | `helpers/_background.scss`     | `$exclude-background-helpers` | Core          | `--mx-color-background`, `--mx-color-surface`, `--mx-color-{role}` (default = secondary)                          |
| Background color (column) ¹    | `--layoutgrid-column-bg` = `--bg-color`, `--bg-color-secondary`, `--brand-*`                     | `widgets/_layout-grid.scss`    | `$exclude-layout-grid`        | Core          | Same as above                                                                                                     |
| Shade                          | `shade-50` to `shade-900`                                                                        | `_color-variants.scss`         | none, always emitted          | Core          | `--mx-color-{role}-{50..900}`                                                                                     |
| Borders ¹                      | `div-border-toggle-{none,all,top,right,left,bottom}`                                             | `widgets/_div-container.scss`  | `$exclude-div-container`      | Core          | `--mx-border-width-default`, `--mx-color-border`                                                                  |
| Border style ¹                 | `--div-border-style` = `--border-style-{solid,dashed,dotted}`                                    | `widgets/_div-container.scss`  | `$exclude-div-container`      | Core          | Fixed values                                                                                                      |
| Border width ¹                 | `border-width` = `--border-width-{thin,medium,thick}`                                            | inline                         | none                          | Core          | `--mx-border-width-{thin,medium,thick}`                                                                           |
| Border color ¹                 | `border-color` = `--border-color-default`, `--brand-{primary,success,warning,danger}`            | inline                         | none                          | Core          | `--mx-color-border`, `--mx-color-{role}`                                                                          |
| Border radius ¹                | `border-radius` = `--none`, `--border-radius-{s,m,l}`                                            | inline                         | none                          | Core          | `--mx-radius-{sm,md,lg}`                                                                                          |
| Shadow ¹                       | `shadow-{none,small,medium,large}`                                                               | `helpers/_helper-classes.scss` | `$exclude-helper-classes`     | Core + Legacy | `--mx-shadow-{sm,md,lg}`                                                                                          |
| Overflow ¹                     | `div-overflow-{visible,hidden,auto}`                                                             | `widgets/_div-container.scss`  | `$exclude-div-container`      | Core          | Structural                                                                                                        |
| Align content (deprecated)     | `row-{left,center,right}`, `col-{left,center,right}`                                             | `helpers/_helper-classes.scss` | `$exclude-helper-classes`     | Core          | Structural                                                                                                        |

Shadow: `.shadow-*` also adds a 1px border in `--shadow-color-border` and a bottom margin of 5, 15 or 25px. That is Atlas
look, not a shadow. Core 5 sets only `box-shadow`; Legacy adds the border and the margin.

Shade: the rule is `.background-{role}.shade-N` (and `.text-{role}.shade-N`). It does nothing on Background Primary or
Secondary, and nothing without a Brand background. No switch removes it.

### Layout grid (`LayoutGrid`, `LayoutGridRow`)

| Property                             | Sets                                                                           | Styled in                   | Switch                 | Verdict  | Tokens                                                   |
| ------------------------------------ | ------------------------------------------------------------------------------ | --------------------------- | ---------------------- | -------- | -------------------------------------------------------- |
| Card style (grid), Cards style (row) | `card-grid`, `cards`                                                           | `widgets/_layout-grid.scss` | `$exclude-layout-grid` | Core     | `--card-*` (see Card style)                              |
| Background color                     | `--layoutgrid-column-bg` (as the column)                                       | `widgets/_layout-grid.scss` | `$exclude-layout-grid` | Core     | `--mx-color-background`, `-surface`, `--mx-color-{role}` |
| Column gap                           | `--layoutgrid-column-gap` = `--spacing-none`, `--spacing-{small,medium,large}` | `widgets/_layout-grid.scss` | `$exclude-layout-grid` | Core     | `--mx-space-{none,sm,md,lg}`                             |
| Row gap (grid)                       | `--layoutgrid-row-gap` = `--none`, `--spacing-{small,medium,large}`            | `widgets/_layout-grid.scss` | `$exclude-layout-grid` | Core     | `--mx-space-{none,sm,md,lg}`                             |
| Spacing, Hide on (row)               | as all widgets                                                                 |                             |                        | as above |                                                          |

### Button

| Property   | Sets                                | Styled in                                           | Switch                                       | Verdict | Tokens                                                |
| ---------- | ----------------------------------- | --------------------------------------------------- | -------------------------------------------- | ------- | ----------------------------------------------------- |
| Size       | `btn-sm`, `btn-lg`                  | `helpers/_button.scss`, Bootstrap                   | `$exclude-button-helpers`                    | Core    | `--btn-*` on `--mx-font-size-{sm,lg}`, `--mx-space-*` |
| Weight     | `text-{light,normal,semibold,bold}` | `helpers/_typography.scss`                          | `$exclude-typography-helpers` (not button's) | Core    | `--mx-font-weight-{light,normal,semibold,bold}`       |
| Align icon | `btn-icon-right`, `btn-icon-top`    | `helpers/_button.scss`                              | `$exclude-button-helpers`                    | Core    | Structural                                            |
| Style      | `btn-style-icon`                    | `helpers/_button.scss`, `base/mixins/_buttons.scss` | `$exclude-button-helpers`                    | Core    | `--btn-*`                                             |
| Full width | `btn-block`                         | `helpers/_button.scss`, Bootstrap                   | `$exclude-button-helpers`                    | Core    | Structural                                            |
| Border     | `btn-bordered`                      | `widgets/_button.scss`, `base/mixins/_buttons.scss` | `$exclude-button`                            | Core    | `--btn-*` on `--mx-color-{role}`                      |

### Lists, grids, data view, group box

| Widget        | Property                | Sets                                                                         | Styled in                                           | Switch                           | Verdict | Tokens                                                                     |
| ------------- | ----------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------- | -------------------------------- | ------- | -------------------------------------------------------------------------- |
| List view     | Style                   | `listview-{lined,striped,bordered,stylingless}`                              | `helpers/_list-view.scss`                           | `$exclude-list-view-helpers`     | Core    | `--grid-*` on `--mx-color-border`, `--mx-color-surface-subtle`             |
| List view     | Hover style, Row size   | `listview-hover`, `listview-sm`, `listview-lg`                               | `helpers/_list-view.scss`                           | `$exclude-list-view-helpers`     | Core    | `--mx-color-surface-subtle`, `--mx-space-{sm,lg}`                          |
| Data view     | Background color, Shade | as Container                                                                 | as Container                                        | as Container                     | Core    | as Container                                                               |
| Data view     | Background footer       | `--dataview-controls-bg` = `--bg-color`, `--bg-color-secondary`, `--brand-*` | `widgets/_data-view.scss`                           | `$exclude-data-view`             | Core    | `--mx-color-background`, `-surface`, `--mx-color-{role}`                   |
| Data grid 1   | Style                   | `datagrid-{striped,bordered,lined}`                                          | `helpers/_data-grid.scss`                           | `$exclude-data-grid-helpers`     | Core    | `--grid-*`                                                                 |
| Data grid 1   | Hover style, Row size   | `datagrid-hover`, `datagrid-sm`, `datagrid-lg`                               | `helpers/_data-grid.scss`                           | `$exclude-data-grid-helpers`     | Core    | `--grid-*`                                                                 |
| Template grid | Style, Hover style      | `templategrid-{striped,bordered,lined,stylingless}`, `templategrid-hover`    | `helpers/_template-grid.scss`                       | `$exclude-template-grid-helpers` | Core    | `--grid-*`                                                                 |
| Group box     | Style                   | `groupbox-{primary,secondary,success,warning,danger,transparent}`            | `helpers/_group-box.scss`                           | `$exclude-group-box-helpers`     | Core    | `--groupbox-*` on `--mx-color-{role}`, `--mx-color-on-{role}`              |
| Group box     | Callout style           | `groupbox-callout`                                                           | `helpers/_group-box.scss`                           | `$exclude-group-box-helpers`     | Core    | `--callout-*` on `--mx-color-{role}-subtle`, `--mx-color-on-{role}-subtle` |
| Table         | Style, Compact          | `table-bordered`, `table-lined`, `table-compact`                             | `helpers/_table.scss`, Bootstrap (`table-bordered`) | `$exclude-table-helpers`         | Core    | `--grid-border-color` on `--mx-color-border`                               |

Data grid 1 and the template grid are deprecated built-in widgets. They keep neutral styling while Studio Pro offers them
(decision 3).

### Image, label, tab container, text, navigation

| Widget                                     | Property                  | Sets                                                                                                | Styled in                                                                        | Switch                                                   | Verdict | Tokens                                                                                                                       |
| ------------------------------------------ | ------------------------- | --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Static and dynamic image viewer            | Style                     | `img-rounded`, `img-thumbnail`, `img-circle`                                                        | `helpers/_image.scss`, Bootstrap                                                 | `$exclude-image-helpers`                                 | Core    | `--mx-radius-md`, `--mx-radius-full`; thumbnail `--mx-color-border`, `--mx-color-surface`, `--mx-radius-sm`, `--mx-space-xs` |
| Static and dynamic image viewer            | Center, Fit               | `img-center`, `img-{fill,contain,cover,scale-down}`                                                 | `helpers/_image.scss`                                                            | `$exclude-image-helpers`                                 | Core    | Structural                                                                                                                   |
| Label                                      | Style                     | `label-{primary,secondary,success,warning,danger}`                                                  | `helpers/_label.scss`, Bootstrap (not `label-secondary`)                         | `$exclude-label`, `$exclude-label-helpers`               | Core    | `--label-*` on `--mx-color-{role}`, `--mx-color-on-{role}`                                                                   |
| Tab container                              | Style                     | `tab-{pills,lined,bordered,wizard}`                                                                 | `helpers/_tab-container.scss`                                                    | `$exclude-tab-container-helpers`                         | Core    | `--tabs-*` on `--mx-color-border`, `--mx-color-primary`, `--mx-color-surface`, `--mx-radius-default`, `--mx-space-*`         |
| Tab container                              | Tab position, Justify     | `tab-{left,center,right}`, `tab-justified`                                                          | `helpers/_tab-container.scss`                                                    | `$exclude-tab-container-helpers`                         | Core    | Structural                                                                                                                   |
| Text                                       | Size                      | `text-small`, `text-large`                                                                          | `helpers/_typography.scss`                                                       | `$exclude-typography-helpers`                            | Core    | `--mx-font-size-{sm,lg}`                                                                                                     |
| Text                                       | Weight                    | `text-{light,normal,semibold,bold}`                                                                 | `helpers/_typography.scss`                                                       | `$exclude-typography-helpers`                            | Core    | `--mx-font-weight-*`                                                                                                         |
| Text                                       | Color                     | `text-header`, `text-detail`, `text-default`, `text-{primary,success,warning,danger}`, `text-white` | `helpers/_typography.scss`, Bootstrap (role names)                               | `$exclude-typography-helpers`                            | Core    | `--mx-color-text-heading`, `-text-muted`, `-text`, `--mx-color-{role}`, `--mx-color-text-inverse`                            |
| Text                                       | Color shade               | `shade-100` to `shade-900`                                                                          | `_color-variants.scss`                                                           | none                                                     | Core    | `--mx-color-{role}-{100..900}`                                                                                               |
| Text                                       | Alignment                 | `text-{left,center,right} d-block`                                                                  | `helpers/_typography.scss`, `helpers/_helper-classes.scss`, Bootstrap            | `$exclude-typography-helpers`, `$exclude-helper-classes` | Core    | Structural                                                                                                                   |
| Text                                       | Letter case, Wrap options | `text-{lowercase,uppercase,capitalize}`, `text-break`, `text-nowrap`                                | `helpers/_typography.scss`, Bootstrap                                            | `$exclude-typography-helpers`                            | Core    | Structural                                                                                                                   |
| Menu bar, navigation tree, simple menu bar | Hide icons                | `hide-icons`                                                                                        | `helpers/_navigation-bar.scss`, `_navigation-tree.scss`, `_simple-menu-bar.scss` | the widget's `-helpers` switch                           | Core    | Structural                                                                                                                   |

### Pluggable widgets (widget move)

These leave Atlas Core with their widget. Until the widget move they stay in core and move onto tokens like the rest. The
tokens column is what the widget would read after the move (open question 7 of the tokens plan: semantic tokens only).

| Widget          | Property                                | Sets                                                                                                                     | Styled in                                                             | Switch                                                     | Tokens                                                                                  |
| --------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Badge           | Style                                   | `label-{primary,secondary,success,warning,danger}`                                                                       | `helpers/_label.scss` (shared with Label)                             | `$exclude-label-helpers`                                   | `--mx-color-{role}`, `--mx-color-on-{role}`, `--mx-radius-full`                         |
| Badge button    | Style, Size, Full width, Border         | `btn-{primary,secondary,success,warning,danger}`, `btn-sm`, `btn-lg`, `btn-block`, `btn-bordered`                        | `helpers/_badge-button.scss`, `helpers/_button.scss`                  | `$exclude-badge-button-helpers`, `$exclude-button-helpers` | `--mx-color-{role}`, `--mx-color-on-{role}`                                             |
| Progress bar    | Striped bar, Bar color, Size            | `progress-striped`, `progress-bar-{primary,success,warning,danger}`, `progress-bar-{small,medium,large}`                 | `widgets/_progress-bar.scss`, `helpers/_progress-bar.scss`, Bootstrap | `$exclude-progress-bar(-helpers)`                          | `--mx-color-{role}`, `--mx-color-surface-subtle`, `--mx-radius-default`                 |
| Progress circle | Bar color, Size                         | `widget-progress-circle-{primary,success,warning,danger}`, `-thickness-{small,medium,large}`                             | `helpers/_progress-circle.scss`                                       | `$exclude-progress-circle-helpers`                         | `--mx-color-{role}`                                                                     |
| Switch          | Style                                   | `widget-switch-brand-{primary,secondary,success,warning,danger}`                                                         | `widgets/_switch.scss` (generated by `@include style`)                | `$exclude-custom-switch`                                   | `--mx-color-{role}`                                                                     |
| Switch          | Device style                            | `iOS`, `android`                                                                                                         | `widgets/_switch.scss` (`.android` only)                              | `$exclude-custom-switch`                                   | Android look is Atlas-only (question 6)                                                 |
| Star rating     | Size                                    | `widget-rating-small`, `widget-rating-large`                                                                             | `helpers/_rating.scss`                                                | `$exclude-rating-helpers`                                  | `--mx-font-size-{sm,lg}`                                                                |
| Accordion       | Borders, Striped, Compact               | `widget-accordion-bordered-{all,horizontal,none}`, `-striped`, `-compact`                                                | `helpers/_accordion.scss`                                             | `$exclude-accordion-helpers`                               | `--mx-color-border`, `--mx-color-surface-subtle`, `--mx-space-*`                        |
| Image           | Align content                           | `row-{left,center,right}`, `col-{left,center,right}`                                                                     | `helpers/_helper-classes.scss`                                        | `$exclude-helper-classes`                                  | Structural                                                                              |
| Image           | Image style, Center, Image fit, Opacity | `img-{rounded,circle,square}`, `img-center`, `img-{fill,contain,cover,scale-down,auto}`, `img-opacity-{low,medium,high}` | `helpers/_image.scss`                                                 | `$exclude-image-helpers`                                   | `--mx-radius-md`, `--mx-radius-full`; opacity fixed values                              |
| Image           | Icon color                              | `color` = `--brand-{primary,success,warning,danger}`, `--link-color`                                                     | inline                                                                | none                                                       | `--mx-color-{role}`, `--mx-color-link`                                                  |
| Slider          | Style                                   | `widget-slider-{primary,success,warning,danger}`                                                                         | `helpers/_slider.scss`                                                | `$exclude-slider-helpers`                                  | `--mx-color-{role}`                                                                     |
| Range slider    | Style                                   | `widget-range-slider-{primary,success,warning,danger}`                                                                   | `helpers/_range-slider.scss`                                          | `$exclude-range-slider-helpers`                            | `--mx-color-{role}`                                                                     |
| Tooltip         | Show inline                             | `widget-tooltip-inline`                                                                                                  | `widgets/_tooltip.scss`                                               | `$exclude-tooltip`                                         | Structural                                                                              |
| Combo box       | Hide background                         | `hide-bg`                                                                                                                | `widgets/_combobox.scss`                                              | `$exclude-combobox`                                        | Structural                                                                              |
| Combo box       | Color                                   | `--cb-text-color` = `--font-color-{header,detail,default,contrast}`, `--brand-*`                                         | `widgets/_combobox.scss`                                              | `$exclude-combobox`                                        | `--mx-color-text-heading`, `-text-muted`, `-text`, `-text-inverse`, `--mx-color-{role}` |

The Image widget shares `img-*`, `row-*` and `col-*` with the built-in image viewers and the deprecated Align content.
With the widget move the widget copies the rules it needs; core keeps them for the built-in widgets. The same holds for Badge
(`label-*`, shared with Label) and Badge button (`btn-*`, shared with Button).

### Switches and design properties

A design property keeps offering its options when the switch that styles them is set. Three groups:

| Group                                  | Design properties                                                                                                                                                                                 | Effect of the switch                                      |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| Classes behind one area switch         | Most of the tables above                                                                                                                                                                          | The option does nothing. This is the #9 case              |
| Classes behind another widget's switch | Button Weight (`$exclude-typography-helpers`), Text Alignment `d-block` and Align self (`$exclude-helper-classes`), Label width (`$exclude-layout-grid`), Form orientation (`$exclude-bootstrap`) | A switch for one area breaks a property of another widget |
| No switch                              | Shade, Color shade (`_color-variants.scss`); Border width, color, radius and Icon color (inline values)                                                                                           | Always works, as long as the variables exist              |

Recommendation: keep #9 open, but fix the second group in core 5. Each design property should depend only on its own
widget's switch, or on a shared helpers switch that says so. Button Weight should not need the typography helpers.

### Broken in 4.x

Found while mapping. Each option is stored in pages, so it cannot simply be removed.

| Design property               | Option                        | Problem                                                                                      |
| ----------------------------- | ----------------------------- | -------------------------------------------------------------------------------------------- |
| Data grid 1 Style             | Lined                         | `datagrid-lined` has no rule. It looks like the default style                                |
| Template grid Style           | Bordered                      | `templategrid-bordered` has no rule                                                          |
| Image (pluggable) Image style | Square                        | `img-square` has no rule. Square is the default look                                         |
| Data view Background footer   | Brand Secondary, Brand Danger | Reads `--background-default` and `--bg-danger`, which do not exist (also in the tokens plan) |
| Text Color shade with Default | 100 to 900                    | `text-default` is the text color, but its shades come from `--brand-default` (secondary)     |

Also, outside the design properties: `helpers/_background.scss` reads `--brand-primay-600`, `--brand-primay-900` and
`--brand--primary-300` (`background-inverse-*`), which do not exist.

## 2. Bootstrap class names

Sources:

-   **C**: the crawl of the reference app (the earlier Bootstrap plan, check 2): 94 Bootstrap names present in the DOM. The raw list
    was not kept; the names below come from the groups the plan published. Rerun the crawl to confirm (the earlier Bootstrap plan,
    step 3) before step 5 reaches the helpers.
-   **M n**: set by hand in the model, n uses (the earlier Bootstrap plan, check 3).
-   **DP**: set by a design property (section 1).
-   **SP**: set by the client for a built-in widget or a Studio Pro property (Button style, layout grid columns).

"Atlas" means an Atlas Core file outside `core/_legacy/` styles the name today. "WC" means Atlas Web Content does.

### Structural: stays in Atlas Core on tokens

| Name                                                                  | Source                | Atlas today                                                    | Note                                                                  |
| --------------------------------------------------------------------- | --------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------- |
| `row`                                                                 | C, SP                 | `widgets/_layout-grid.scss`, `_data-view.scss`; WC springboard | Layout grid                                                           |
| `col`, `col-1` to `-12`, `col-{sm,md,lg,xl}-N`                        | C, SP                 | `widgets/_layout-grid.scss` (generated)                        |                                                                       |
| `col-xs-1` to `-12`, `col-*-offset-*`, `col-*-push-*`, `col-*-pull-*` | C (`col-xs`)          | none: only `_bootstrap-rtl.scss`                               | Core must adopt them (question 9)                                     |
| `container`, `container-fluid`                                        | C                     | none                                                           | Adopt in the layout grid file                                         |
| `clearfix`                                                            | C                     | none                                                           | Adopt in helpers                                                      |
| `center-block`                                                        | M 2                   | none                                                           | Adopt in helpers                                                      |
| `pull-left`, `pull-right`                                             | DP                    | `helpers/_helper-classes.scss`                                 | Use logical properties                                                |
| `hidden`, `hide`, `show`, `invisible`                                 | C (`hidden`)          | `helpers/_helper-classes.scss`                                 |                                                                       |
| `hidden-xs`, `-sm`, `-md`, `-lg`                                      | M 1                   | `helpers/_helper-classes.scss`                                 |                                                                       |
| `visible-{xs,sm,md,lg}` and `-block`, `-inline`, `-inline-block`      | none                  | none                                                           | Never matched; kept by decision 14 (question 13)                      |
| `hidden-print`, `visible-print*`                                      | C (print rules)       | none                                                           | Adopt with the print rules                                            |
| `text-left`, `-right`, `-center`, `-justify`                          | C, M, DP              | `helpers/_typography.scss`                                     | Use `start`/`end`                                                     |
| `text-nowrap`, `-lowercase`, `-uppercase`, `-capitalize`              | C, M, DP              | `helpers/_typography.scss`                                     |                                                                       |
| `text-primary`, `-success`, `-warning`, `-danger`                     | C, M, DP              | `helpers/_typography.scss`                                     | `--mx-color-{role}`                                                   |
| `text-info`                                                           | none                  | `helpers/_typography.scss`                                     | No info role; maps to primary as today                                |
| `text-muted`                                                          | none                  | none                                                           | `--mx-color-text-muted`. Cheap, and the name is common in custom HTML |
| `h1` to `h6` (classes)                                                | C                     | `widgets/_typography.scss`                                     | `--mx-font-size-h1` to `-h6`                                          |
| `img-rounded`, `img-circle`, `img-thumbnail`                          | C, DP                 | `helpers/_image.scss`                                          | `--mx-radius-*`                                                       |
| `img-responsive`                                                      | none                  | none                                                           | `max-width: 100%`. Adopt in image helpers                             |
| `btn-block`                                                           | DP                    | `helpers/_button.scss`                                         |                                                                       |
| `glyphicon` and all `glyphicon-*` codes                               | C, M                  | `widgets/_glyphicon.scss` (base only)                          | Decision 13. The code table moves out of the Bootstrap file           |
| `active`, `disabled`, `open`                                          | C, M (`disabled`), SP | many widget files                                              | State classes the client sets                                         |
| `sr-only`, `sr-only-focusable`                                        | SP                    | `base/_base.scss`                                              | Accessibility. Already Atlas-owned                                    |

### Built-in widget markup: stays in Atlas Core, neutral in the widget file

The client renders these names on built-in widgets. Core keeps neutral rules on tokens; the Atlas 4 look of each moves
to Legacy with its widget area (Atlas Legacy plan, step 5).

| Name                                                                              | Source            | Atlas today                                                                         | Note                                                               |
| --------------------------------------------------------------------------------- | ----------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `btn`                                                                             | C, M 2, SP        | `widgets/_button.scss`, `helpers/_button.scss`, others; WC controlgroup, heroheader | Button                                                             |
| `btn-sm`, `btn-lg`                                                                | C, DP             | `helpers/_button.scss`                                                              | `btn-xs` never matched: Legacy                                     |
| `btn-default`, `-primary`, `-inverse`, `-info`, `-success`, `-warning`, `-danger` | SP (Button style) | `helpers/_button.scss`                                                              | Not in Bootstrap's copy. Question 1                                |
| `btn-link`                                                                        | none              | `base/mixins/_buttons.scss`                                                         |                                                                    |
| `caret`, `dropdown-toggle`                                                        | C                 | navigation bar and tree, button mixins                                              |                                                                    |
| `dropdown`, `dropdown-menu`                                                       | C, SP             | `widgets/_navigation-bar.scss`, helpers                                             | Pop-up menu and navigation sub menus                               |
| `form-control`, `form-group`, `control-label`, `form-control-static`              | C, M, SP          | `widgets/_input.scss`, others; WC chat                                              |                                                                    |
| `form-horizontal`                                                                 | C                 | `widgets/_input.scss` (`@extend`)                                                   | Adopt the Bootstrap rules into core (question 8)                   |
| `has-error`, `has-feedback`, `form-control-feedback`                              | C, M 4            | `widgets/_input.scss`, `base/_base.scss`; WC alert                                  | Validation                                                         |
| `radio`, `checkbox`                                                               | C                 | `widgets/_radio-button.scss`                                                        |                                                                    |
| `nav`, `nav-tabs`, `nav-pills`, `tab-content`, `tab-pane`                         | C, SP             | `widgets/_navigation-bar.scss`; tab container uses `mx-tabcontainer-*`              | Tab container, navigation bar                                      |
| `navbar`, `navbar-nav`, `navbar-default`                                          | C, SP             | none (Bootstrap only)                                                               | Navigation bar. Base rules shape the layouts                       |
| `navbar-brand`                                                                    | C, M 4            | `layouts/_layout-atlas.scss`                                                        | The Atlas layouts set it. Do not rely on Bootstrap's float         |
| `table`                                                                           | C, SP             | `helpers/_helper-classes.scss`, `widgets/_pop-up-menu.scss`                         | Table widget                                                       |
| `table-bordered`                                                                  | C, DP             | `helpers/_table.scss`                                                               | Question 1                                                         |
| `label`, `label-{primary,secondary,success,warning,danger}`                       | C, M, DP          | `widgets/_label.scss`, `helpers/_label.scss`                                        | Question 1                                                         |
| `modal-dialog`, `-content`, `-header`, `-footer`, `-body`, `-title`, `close`      | SP (not crawled)  | `widgets/_modal.scss`                                                               | Dialogs. Check by interaction (the earlier Bootstrap plan, step 3) |
| `btn-group`, `btn-group-vertical`                                                 | M 1, M 2          | none; WC controlgroup                                                               | Question 14                                                        |

### Atlas Web Content (decision 12)

| Name                                             | Source       | Today                                                                                       | Note                                                                       |
| ------------------------------------------------ | ------------ | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `alert`                                          | C, M 31      | WC `buildingblocks/_alert.scss`; also core `base/_login.scss`, `helpers/_progress-bar.scss` | Core's own uses get their own selectors (question 12)                      |
| `alert-success`, `alert-warning`, `alert-danger` | C, M 1, 4, 4 | WC `buildingblocks/_alert.scss`                                                             |                                                                            |
| `alert-info`                                     | C, M 11      | none outside Bootstrap                                                                      | Most used alert, missing in WC (question 11)                               |
| `alert-primary`                                  | none         | WC `buildingblocks/_alert.scss`                                                             | Not a Bootstrap 3 name                                                     |
| `breadcrumb`                                     | C, M 10      | WC `buildingblocks/_breadcrumb.scss`                                                        | WC styles `.breadcrumb-item`; Bootstrap's `li + li::before` goes to Legacy |
| `btn-group` (inside `.controlgroup`)             | M            | WC `buildingblocks/_controlgroup.scss`                                                      | WC owns the spacing; the group itself is question 14                       |

### Pluggable widgets (widget move)

| Name                                                                  | Source | Atlas today                                                | Widget                            |
| --------------------------------------------------------------------- | ------ | ---------------------------------------------------------- | --------------------------------- |
| `badge`                                                               | C, M 6 | `widgets/_badge.scss`, `widgets/_badge-button.scss`        | Badge, Badge button (question 10) |
| `progress`, `progress-bar`, `progress-striped`, `progress-bar-{role}` | DP     | `widgets/_progress-bar.scss`, `helpers/_progress-bar.scss` | Progress bar                      |
| `pagination`                                                          | none   | `widgets/_pagination.scss` (`.widget-pagination`)          | Pagination                        |

### Look: Atlas Legacy

No rule matched in the crawl, nothing in the model sets them, no design property offers them, and Atlas Core does not
restyle them. A new app on a neutral design system would not miss them (decision 2). They stay in Legacy's copy of
Bootstrap and leave Atlas Core in 5.0.0.

| Family                 | Names                                                                                                                                                                                                                                                                  |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Components             | `panel*`, `well*`, `jumbotron`, `thumbnail`, `caption`, `list-group*`, `media*`, `carousel*`, `pager`, `next`, `previous`, `embed-responsive*`, `page-header`                                                                                                          |
| Pop-ups                | `popover*`, `tooltip`, `tooltip-arrow`, `tooltip-inner`, `arrow`, `modal-backdrop`, `modal-open`, `modal-sm`, `modal-lg`, `modal-scrollbar-measure`, `fade`, `in`                                                                                                      |
| Alerts                 | `alert-link`, `alert-dismissible`, `alert-dismissable`                                                                                                                                                                                                                 |
| Buttons                | `btn-xs`, `btn-toolbar`, `btn-group-justified`, `btn-group-{lg,sm,xs}`                                                                                                                                                                                                 |
| Forms                  | `form-inline`, `form-group-{lg,sm}`, `input-group*`, `input-{lg,sm}`, `has-success`, `has-warning`, `help-block`, `checkbox-inline`, `radio-inline`                                                                                                                    |
| Navigation             | `nav-stacked`, `nav-justified`, `nav-tabs-justified`, `nav-divider`, `navbar-{inverse,fixed-*,static-top,header,collapse,toggle,form,btn,text,link,left,right}`, `icon-bar`, `dropup`, `dropdown-header`, `dropdown-backdrop`, `dropdown-menu-{left,right}`, `divider` |
| Tables                 | `table-striped`, `table-hover`, `table-condensed`, `table-responsive`, and the cell states `success`, `info`, `warning`, `danger` on `tr`/`td` (not `active`, a core state class)                                                                                      |
| Labels                 | `label-default`, `label-info` (Atlas restyles them, no design property sets them)                                                                                                                                                                                      |
| Typography and helpers | `lead`, `small`, `mark`, `initialism`, `blockquote-reverse`, `dl-horizontal`, `list-inline`, `list-unstyled`, `pre-scrollable`, `text-hide`, `bg-*`, `affix`, `collapse`, `collapsing`                                                                                 |
| Pagination sizes       | `pagination-lg`, `pagination-sm`                                                                                                                                                                                                                                       |

Risk: `web-widgets` sources reference `table-striped`, `table-hover`, `btn-group`, `alert-danger`, `tab-content` and
`visible-*` (the earlier Bootstrap plan, risks). Step 5 must check them against this list.

## 3. Borderline cases and open questions

| #   | Question                                                                                                                                                       | Recommendation                                                                                                                                                                                                                                                            |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Decision 14 calls `label-*` and button variants look classes. Decision 10 keeps the design properties and Studio Pro's Button style that set them. Which wins? | Decision 10. Core keeps `label-{role}`, `btn-{role}`, `btn-sm`, `btn-lg`, `table-bordered` and `img-*` with neutral rules on tokens; Legacy restores the 4.x look. Read decision 14 as "Bootstrap's rules for these names", not the names. Same as tokens plan question 4 |
| 2   | Spacing M and L are responsive in 4.x. Keep that in core?                                                                                                      | No. Core 5 applies `--mx-space-md` and `--mx-space-lg` at every size. Legacy keeps `get-responsive-spacing-*`. Only `--m-spacing-large` differs today (16px instead of 24px)                                                                                              |
| 3   | Shadow adds a border and a bottom margin. Part of the design property?                                                                                         | No. Core sets only `box-shadow: var(--mx-shadow-*)`. The border and margin are Atlas look and go to Legacy                                                                                                                                                                |
| 4   | Should Background color also set the text color (`--mx-color-on-{role}`)?                                                                                      | Not in 5.0.0. 4.x does not, and Legacy would have to undo it. Propose it as a later change, with the widget teams                                                                                                                                                         |
| 5   | Shade does nothing on Background Primary and Secondary, and Text "Default" shades the secondary scale                                                          | Keep the behaviour, so pages do not change. Map `text-default` shades to `--mx-color-secondary-{n}` as today and document it                                                                                                                                              |
| 6   | Switch Device style Android: platform mimicry with its own color mix. Atlas-only?                                                                              | Yes, but keep both options in core's `design-properties.json`. Core draws one neutral switch for both; Legacy restores `.android`. The widget move hands it to the Switch widget. No Legacy `design-properties.json` is needed for it                                     |
| 7   | Broken options (section 1): fix in 4.x or in core 5?                                                                                                           | Data view footer and the background typos: fix in a 4.x patch. `templategrid-bordered`: implement in core 5 on tokens. `datagrid-lined`, `img-square`: no rule needed, document as the default look                                                                       |
| 8   | Form orientation and Label width `@extend` `.form-horizontal` (Bootstrap) and `.col-{bp}-N`. The extend fails across modules                                   | Adopt Bootstrap's `.form-horizontal` rules into `widgets/_input.scss` and write the label widths as plain rules, before Bootstrap leaves core. Until then Legacy's `_extends.scss` covers it (WC-3702)                                                                    |
| 9   | `col-xs-*`, offsets, push and pull exist only in `_bootstrap-rtl.scss`                                                                                         | Adopt all of them in `widgets/_layout-grid.scss` with logical properties. A grid that stops being a grid is the case decision 14 guards against                                                                                                                           |
| 10  | `badge` is set by hand (6 uses) and is also the Badge widget's class                                                                                           | The Badge widget owns `.badge` (widget move). Until then core keeps it in `widgets/_badge.scss`. Legacy keeps Bootstrap's `.badge` for hand use                                                                                                                           |
| 11  | `alert-info` (11 uses) has no rule in Atlas Web Content                                                                                                        | Web Content adds `.alert-info` on `--mx-color-primary-subtle` and `--mx-color-on-primary-subtle` (there is no info role, tokens plan question 2)                                                                                                                          |
| 12  | Core uses `.alert` itself: login page, progress bar text, and the validation message reads `--alert-danger-*`                                                  | Core moves these onto its own selectors and tokens (`--mx-color-danger-subtle`, `--mx-color-on-danger-subtle`). Web Content then owns `.alert` alone                                                                                                                      |
| 13  | `visible-*` never matched. Keep?                                                                                                                               | Keep, per decision 14. About 30 small rules; `web-widgets` uses them                                                                                                                                                                                                      |
| 14  | `btn-group`, `btn-group-vertical`: set in WorkflowCommons snippets and used by Web Content's control group                                                     | Core keeps the grouping (inline flex, adjacent buttons) in `helpers/_button.scss`: it is structure, and Web Content and other modules need it. Size variants go to Legacy                                                                                                 |
| 15  | Deprecated options (Align content, Data grid 1, Template grid)                                                                                                 | Keep in core while Studio Pro offers them (decision 3), on tokens. Do not move deprecated options to Legacy: pages would lose them without Legacy                                                                                                                         |
| 16  | `text-white` (Contrast) and `background-default` (Brand Secondary) carry 4.x names                                                                             | Keep the class names: they are stored in pages. Only the variables change (`--mx-color-text-inverse`, `--mx-color-secondary`)                                                                                                                                             |
| 17  | Design properties of the Image widget reuse core helper classes                                                                                                | With the widget move the Image widget copies `img-*` and `row-*`/`col-*` rules. Core keeps them for the built-in image viewers                                                                                                                                            |

## Next steps

1. Review this list with the decisions in the Atlas Legacy plan; amend decision 14 if question 1 is accepted.
2. Rerun the crawl with interaction and phone/tablet profiles (the earlier Bootstrap plan, step 3) and store its class list in
   `packages/atlas/e2e`, so the "Look: Atlas Legacy" table can be checked against real data.
3. Use the tables as the checklist for step 5 of the Atlas Legacy plan, area by area.
