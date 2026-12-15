# Atlas plan: semantic tokens

Part of the Atlas 5 epic WC-3701: step 3 of "Work, in order" in [Atlas Legacy](atlas-plan-legacy.md).
Status: proposal for review, nothing implemented. Written 27-11-2026 for WC-3704 (epic WC-3701). Revised 08-12-2026
after the first design review: role meanings and families in the names, a grammar, selection tokens, a palette layer,
a contrast contract, shell tokens by region, and a type scale.

## Why

Atlas Core 5 owns a semantic token layer with neutral names (decision 11). Atlas Core styles on it, design properties
style on it (decision 10), and pluggable widgets will read it once their styling leaves Atlas Core. An app puts its own design system on top by
setting these tokens. Atlas Legacy maps the 4.x names onto them and carries the Atlas 4 values.

The names are a public contract. They need review with the widget teams before anything uses them (open question 2 of
the Atlas Legacy plan). This plan changes no styles.

## Scope

| In                                                                                                                 | Out                                                     |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| Names and neutral defaults of the semantic tokens                                                                  | Moving Atlas Core onto them (Atlas Legacy plan, step 5) |
| Mapping of every variable in `atlas_legacy/web/themes/_theme-default.scss` (407, moved from Atlas Core in WC-3702) | New names for component tokens                          |
| How Atlas Legacy maps the 4.x names                                                                                | The native theme                                        |
| How the design properties are expressed in the tokens                                                              | A token file format (open question 9)                   |

## Token layers

| Layer              | Prefix                                 | What it is                                                      | Who reads it                                     | Stability                           |
| ------------------ | -------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------ | ----------------------------------- |
| Palette            | `--mx-palette-*`                       | Raw colors and shade scales. Inputs                             | Design properties (Shade), themes                | Internal, may change in a minor     |
| Semantic           | `--mx-color-*`, `--mx-space-*`, ...    | The public, themeable API. Each name describes a UI purpose     | Atlas Core, design properties, pluggable widgets | Public API, changes only in a major |
| Platform constants | `--mx-breakpoint-*`                    | Values a theme can read but not change (see Platform constants) | Widgets, design properties                       | Public, read-only                   |
| Component          | `--btn-*`, `--form-*`, `--grid-*`, ... | One component's choices, with defaults on semantic tokens       | The module that owns the component               | Owned and versioned by that module  |

A widget reads semantic tokens, platform constants and its own component tokens, never the palette and never another
module's component tokens. A theme can set any layer except the constants.

## Grammar

Every semantic token reads left to right from general to specific. Each slot is optional except the category:

```text
--mx- {category} - {family} - {role} - {variant} - {property} - {state}
--mx- color      - status   - warning - subtle   - text
--mx- color      - action   - primary -          - bg         - hover
--mx- shell      - sidebar  -         -          - text       - active
--mx- font       - size     - heading-1
--mx- space      - md
```

| Slot     | Values                                                                                                                                                    |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| category | `color`, `space`, `radius`, `border-width`, `shadow`, `focus`, `font`, `line-height`, `layout`, `shell`, `breakpoint`, `palette`                          |
| family   | color: `action`, `status`, `selected`, `surface`, `text`, `border`. shell: `sidebar`, `topbar`. font: `family`, `size`, `weight`                          |
| role     | action: `primary`, `secondary`. status: `success`, `warning`, `danger`. surface: `page`, `container`, `subtle`, `disabled`. text: `heading`, `muted`, ... |
| variant  | `subtle`                                                                                                                                                  |
| property | `bg`, `text`, `border`, `indicator`, `width`, `height`, `color`, `offset`                                                                                 |
| state    | `hover`, `active`, `disabled`                                                                                                                             |
| scale    | Size steps `2xs` to `4xl` take the place of the role. Palette steps `50` to `900` exist only under `--mx-palette-*`                                       |

Consequences:

-   A fill and the text on it are siblings, `-bg` and `-text`, in every family (action, status, selected, shell). Atlas 4
    and Material use an `on-` prefix instead; a property slot keeps the text next to its fill when tokens are sorted.
-   A token with `-bg` is never meant as a text color, and the reverse. The name says which.
-   Raw steps (`-50` to `-900`) never appear in a semantic name.

## Proposed rules

| #   | Rule                                                                                                                                                                               | Why                                                                                                                                                                                                      |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Every semantic token starts with `--mx-`                                                                                                                                           | Design systems use short unprefixed names (`--primary`, `--background`, `--radius` in shadcn/ui, `--gray-1` in Radix, `--size-1` in Open Props). Atlas must not collide with the system put on top of it |
| 2   | Every name follows the grammar above                                                                                                                                               | A consumer can predict what a token changes from its name, without knowing Atlas history or a layout                                                                                                     |
| 3   | Names describe a job, never a component or the Atlas brand. No `brand`, `bar`, `navsidebar`, `navtopbar`                                                                           | A widget that reads `--mx-color-action-primary-bg` means "the fill of the highest-emphasis action", whatever the design system makes it look like                                                        |
| 4   | Every fill has a `-text` sibling for the text and icons on it                                                                                                                      | A widget needs the readable text color for a fill. Atlas 4 had one `--font-color-contrast` for all fills                                                                                                 |
| 5   | Size steps use t-shirt names: `2xs`, `xs`, `sm`, `md`, `lg`, `xl`, `2xl`, ...                                                                                                      | Studio Pro's design properties offer S, M, L. Numbered steps (Radix, Open Props, Tailwind) tie a name to a multiple of a base unit that a design system may not share                                    |
| 6   | Every state is a token of its own. Its default is a `color-mix()` formula, which is a starting value, not the definition of the state                                              | A formula cannot guarantee a good state for every palette. A theme sets any state on its own when the result is too subtle, too strong, or changes the character of the color                            |
| 7   | The 10-step shade scale per role (`50` to `900`) stays, generated from the role color, as palette tokens                                                                           | The Shade design property needs it (decision 10). A design system sets the role color, the scale follows                                                                                                 |
| 8   | Component tokens (`--btn-*`, `--form-*`, `--grid-*`, ...) keep their names. They are 4.x names, so they live in Atlas Legacy (S2). Atlas Core 5 styles on `--mx-*` tokens directly | Renaming them gains nothing for widgets and breaks every theme that sets them. A theme that sets them needs Atlas Legacy. A component token belongs to the module that owns the component                |
| 9   | Atlas Core 5 defines no 4.x name, component tokens included. Atlas Legacy defines all of them                                                                                      | Decision 11 and S2. One way back                                                                                                                                                                         |
| 10  | Every pair of a text or border token and the token it is drawn on meets the contrast contract, in every state                                                                      | A token is only safe to choose without knowing the implementation if every combination it is meant for is readable                                                                                       |
| 11  | Color never carries meaning alone. A status is also shown by an icon or text, and exposed to assistive technology (`role="alert"`, `aria-invalid`, ...)                            | WCAG 1.4.1. A green success badge and a red one must differ in grayscale too. Widgets that read status tokens follow this rule                                                                           |

## Proposed tokens

### Color

Colors come in families. Each token name answers "what job does this color do?", not "which color is it?".

| Family     | Roles                           | Meaning                                                                                              | Not for                                                          |
| ---------- | ------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `action`   | `primary`                       | Highest emphasis: the main call to action of a view (Save, Submit), the strongest accent             | Selection, links, status, brand identity as such                 |
|            | `secondary`                     | Lower emphasis: other buttons, filters, neutral chips. What Atlas 4 called `brand-default`           | Selection, status                                                |
| `status`   | `success`, `warning`, `danger`  | Feedback and outcome: messages, validation, badges. `danger` also marks destructive actions (Delete) | Emphasis. A Save that succeeds is still `action-primary`         |
| `selected` | none                            | The selected or current item: grid and list rows, the current navigation item, the active tab        | Emphasis. Selection can stay quiet when `action-primary` is loud |
| `surface`  | `page`, `container`, ...        | Page and container layers                                                                            | Fills of actions                                                 |
| `text`     | `heading`, `muted`, `link`, ... | Text on surfaces                                                                                     | Text on a fill: that is the fill's `-text` sibling               |
| `border`   | default, `strong`               | Dividers and input borders                                                                           |                                                                  |

Brand identity is not a role. A theme brings its brand in through the values it gives `action-primary`, the shell and
the font. Status roles have a fill and hover states only because Studio Pro offers Success, Warning and Danger buttons.

#### Brand labels in Studio Pro

The design properties say "Brand Primary", "Brand Secondary", "Brand Success". Pages store those option names, so
renaming them would mean a model migration in every app. The labels stay; what they point at changes:

| Studio Pro label     | Token family                    | What an app developer should read it as |
| -------------------- | ------------------------------- | --------------------------------------- |
| Brand Primary        | `--mx-color-action-primary-*`   | The main action color of the theme      |
| Brand Secondary      | `--mx-color-action-secondary-*` | The quieter action color of the theme   |
| Brand Success, ...   | `--mx-color-status-*`           | The status colors of the theme          |
| Background Primary   | `--mx-color-surface-page`       | The page                                |
| Background Secondary | `--mx-color-surface-container`  | Cards and containers                    |

The design-properties docs and the Studio Pro tooltips explain this mapping. Renaming the labels is a later, separate
decision with its own migration (open question 21).

#### Action and status

Every role has the same set:

| Token                                    | Use                               | Atlas Core 5 default                                                                            |
| ---------------------------------------- | --------------------------------- | ----------------------------------------------------------------------------------------------- |
| `--mx-color-{family}-{role}-bg`          | Fill: buttons, badges             | See the table below                                                                             |
| `--mx-color-{family}-{role}-text`        | Text and icons on the fill        | See the table below                                                                             |
| `--mx-color-{family}-{role}-bg-hover`    | Fill on hover                     | `color-mix(in srgb, var(--mx-color-{family}-{role}-bg), var(--mx-palette-dark) 12%)`            |
| `--mx-color-{family}-{role}-bg-active`   | Fill when pressed                 | `color-mix(in srgb, var(--mx-color-{family}-{role}-bg), var(--mx-palette-dark) 20%)`            |
| `--mx-color-{family}-{role}-subtle-bg`   | Tinted background: alerts, labels | `color-mix(in srgb, var(--mx-color-{family}-{role}-bg) 10%, var(--mx-color-surface-container))` |
| `--mx-color-{family}-{role}-subtle-text` | Text on the tinted background     | `color-mix(in srgb, var(--mx-color-{family}-{role}-bg), var(--mx-color-text) 30%)`              |

The formulas are defaults only (rule 6). Hover and active darken the fill, so white text on it gets more contrast,
never less. Exceptions in the neutral defaults, both checked against the contrast contract below:

-   `action-primary` is near-black, so darkening shows nothing. Its hover and active mix toward
    `--mx-color-action-primary-text` (12%, 20%): 12.4:1 and 9.4:1.
-   `action-secondary` is a light grey, so its tint is near-white. `--mx-color-action-secondary-subtle-text` is
    `var(--mx-color-text)`.

A theme that sets a fill sets its `-text` sibling with it and checks the pair. A theme with a dark fill other than
`action-primary` sets that role's hover and active too. The mixes are in `srgb`; open question 19 asks whether
`oklch` keeps the character of a color better, which needs a visual review across many palettes before 5.0.0.

| Role               | `-bg`     | `-text`   | Rest   | Hover  | Active | Subtle |
| ------------------ | --------- | --------- | ------ | ------ | ------ | ------ |
| `action-primary`   | `#18181b` | `#ffffff` | 17.7:1 | 12.4:1 | 9.4:1  | 14.5:1 |
| `action-secondary` | `#f4f4f5` | `#18181b` | 16.1:1 | 12.3:1 | 10.1:1 | 17.6:1 |
| `status-success`   | `#15803d` | `#ffffff` | 5.0:1  | 6.1:1  | 7.1:1  | 6.6:1  |
| `status-warning`   | `#a16207` | `#ffffff` | 4.9:1  | 6.0:1  | 6.9:1  | 6.5:1  |
| `status-danger`    | `#b91c1c` | `#ffffff` | 6.5:1  | 7.8:1  | 8.8:1  | 7.9:1  |

Each ratio is `-text` against `-bg` in that state, and `-subtle-text` against `-subtle-bg`.

#### Selection

| Token                           | Use                                                                           | Default                                                                    |
| ------------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `--mx-color-selected-bg`        | Background of a selected row, item or tab                                     | `var(--mx-color-action-primary-subtle-bg)`                                 |
| `--mx-color-selected-bg-hover`  | Selected and hovered                                                          | `color-mix(in srgb, var(--mx-color-selected-bg), var(--mx-color-text) 6%)` |
| `--mx-color-selected-text`      | Text on the selected background                                               | `var(--mx-color-text)`                                                     |
| `--mx-color-selected-indicator` | Bar or line that marks the current item (lined tabs, current navigation item) | `var(--mx-color-action-primary-bg)`                                        |

With the neutral defaults, `--mx-color-selected-bg` is a grey (`#e8e8e8`, text 14.5:1). A design system with a strong
brand primary gets a tint of it, or sets `--mx-color-selected-bg` to a neutral to keep selection quiet.

#### Surface, text, border

| Token                          | Use                                                         | Default                                                                   | On white | On surface-subtle |
| ------------------------------ | ----------------------------------------------------------- | ------------------------------------------------------------------------- | -------- | ----------------- |
| `--mx-color-surface-page`      | Page canvas (design property Background Primary)            | `#ffffff`                                                                 |          |                   |
| `--mx-color-surface-container` | Cards, dialogs, bars (design property Background Secondary) | `#ffffff`                                                                 |          |                   |
| `--mx-color-surface-subtle`    | Table header, row hover                                     | `#fafafa`                                                                 |          |                   |
| `--mx-color-surface-disabled`  | Disabled inputs                                             | `#f4f4f5`                                                                 |          |                   |
| `--mx-color-text`              | Body text                                                   | `#18181b`                                                                 | 17.7:1   | 17.0:1            |
| `--mx-color-text-heading`      | Headings                                                    | `var(--mx-color-text)`                                                    | 17.7:1   | 17.0:1            |
| `--mx-color-text-muted`        | Secondary text, captions                                    | `#52525b`                                                                 | 7.7:1    | 7.4:1             |
| `--mx-color-text-subtle`       | Placeholders                                                | `#71717a`                                                                 | 4.8:1    | 4.6:1             |
| `--mx-color-text-disabled`     | Disabled text                                               | `#71717a`                                                                 | 4.8:1    | 4.6:1             |
| `--mx-color-text-inverse`      | Text on dark surfaces (design property color Contrast)      | `#ffffff`                                                                 |          |                   |
| `--mx-color-text-link`         | Links                                                       | `#1d4ed8`                                                                 | 6.7:1    | 6.4:1             |
| `--mx-color-text-link-hover`   | Links on hover                                              | `color-mix(in srgb, var(--mx-color-text-link), var(--mx-color-text) 30%)` | 9.4:1    | 9.0:1             |
| `--mx-color-border`            | Dividers, card and table borders                            | `#e4e4e7`                                                                 |          |                   |
| `--mx-color-border-strong`     | Input borders, hover borders                                | `#8a8a93`                                                                 | 3.4:1    | 3.3:1             |
| `--mx-focus-color`             | Focus ring                                                  | `var(--mx-color-text-link)`                                               | 6.7:1    | 6.4:1             |
| `--mx-shadow-color`            | Shadow color                                                | `rgb(0 0 0 / 0.1)`                                                        |          |                   |

The defaults are zinc greys with the 700 steps of green, yellow, red and blue from the Tailwind palette, which shadcn/ui
also starts from. Link and focus are independent of `action-primary`: a blue link and focus ring are the browser
convention and stay recognisable when a theme makes its primary a brand color that is hard to read as text. A theme can
point them at its primary when the pair still meets the contract.

### Palette

Palette tokens are inputs, not part of the public API. They exist for the Shade design property (decision 10) and for
themes. Widgets and Atlas Core's own rules do not read them (open question 7).

| Token                            | Use                                                                                           | Default                                                                              |
| -------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `--mx-palette-{role}-{50..900}`  | 10-step shade scale of each action and status role, by role name (`--mx-palette-warning-300`) | Generated as today, by `adjust-color-lightness()` on `--mx-color-{family}-{role}-bg` |
| `--mx-palette-neutral`           | Base of the neutral scale                                                                     | `#71717a`                                                                            |
| `--mx-palette-neutral-{50..900}` | Neutral scale                                                                                 | Generated from `--mx-palette-neutral`                                                |
| `--mx-palette-light`             | Light end that the scales mix toward                                                          | `#ffffff`                                                                            |
| `--mx-palette-dark`              | Dark end that the scales and hover states mix toward                                          | `#000000`                                                                            |

The scales are generated from the semantic role colors, so a theme sets `--mx-color-action-primary-bg` once and the scale
follows. That is the reverse of a classic palette layer (palette first, roles pick from it). It keeps one place to set a
color, and the Shade design property keeps working on any design system.

### Focus

| Token               | Use            | Default                     |
| ------------------- | -------------- | --------------------------- |
| `--mx-focus-color`  | Outline color  | `var(--mx-color-text-link)` |
| `--mx-focus-width`  | Outline width  | `2px`                       |
| `--mx-focus-offset` | Outline offset | `2px`                       |

Components draw `outline: var(--mx-focus-width) solid var(--mx-focus-color)`. Atlas 4 used an offset of `-2px` (inside
the element); the neutral default draws outside, as browsers do.

### Contrast contract

Every semantic default meets these minimums (WCAG 2.2 AA), and a theme that sets a token is expected to keep them.
Atlas Core 5 ships a check script that measures a theme's computed tokens against the table (work step 3 of the
Atlas Legacy plan).

| Pair                                                                                                                         | States               | Minimum | Neutral default, lowest                                         |
| ---------------------------------------------------------------------------------------------------------------------------- | -------------------- | ------- | --------------------------------------------------------------- |
| `--mx-color-{family}-{role}-text` on `--mx-color-{family}-{role}-bg`                                                         | rest, hover, active  | 4.5:1   | 4.9:1 (warning, rest)                                           |
| `--mx-color-{family}-{role}-subtle-text` on `--mx-color-{family}-{role}-subtle-bg`                                           | rest                 | 4.5:1   | 6.5:1 (warning)                                                 |
| `--mx-color-selected-text` on `--mx-color-selected-bg`, `-selected-bg-hover`                                                 | rest, hover          | 4.5:1   | 12.9:1                                                          |
| `--mx-color-text`, `-text-muted`, `-text-heading`, `-text-link` on surface-page, -container, -subtle                         | rest, hover          | 4.5:1   | 6.4:1 (link on surface-subtle)                                  |
| `--mx-color-text-subtle` (placeholders) on surface-page, -container, -subtle                                                 | rest                 | 4.5:1   | 4.6:1 (on surface-subtle)                                       |
| `--mx-shell-{region}-text`, `-text-muted`, `-title` on `--mx-shell-{region}-bg`, `-bg-hover`; `-text-active` on `-bg-active` | rest, hover, current | 4.5:1   | 4.6:1 (text-muted on bg-hover)                                  |
| `--mx-color-border-strong` on surface-page, -container, -subtle                                                              | rest                 | 3:1     | 3.3:1 (on surface-subtle)                                       |
| `--mx-focus-color` on the color around the element (the offset is outside)                                                   | focus                | 3:1     | 6.4:1                                                           |
| `--mx-color-selected-indicator` on `--mx-color-selected-bg`                                                                  | rest                 | 3:1     | 14.5:1                                                          |
| `--mx-color-text-disabled`, `--mx-color-surface-disabled`                                                                    | disabled             | none    | WCAG exempts disabled controls. The default still reaches 4.4:1 |

Not guaranteed: a status role used as text on a tinted surface of another role, and `--mx-color-{family}-{role}-bg` used as text
(the `-bg` in the name says it is not meant for that). Text in a role color uses `--mx-color-{family}-{role}-subtle-text` (design property Color: Brand Success, ...).

Forced-colors mode (Windows high contrast) replaces these colors with system colors. Components must keep borders and
focus outlines, not only backgrounds, so they stay visible there (open question 18).

### Spacing

| Token             | Default | 4.x name             |
| ----------------- | ------- | -------------------- |
| `--mx-space-none` | `0`     | `--spacing-none`     |
| `--mx-space-2xs`  | `2px`   | `--spacing-smallest` |
| `--mx-space-xs`   | `4px`   | `--spacing-smaller`  |
| `--mx-space-sm`   | `8px`   | `--spacing-small`    |
| `--mx-space-md`   | `16px`  | `--spacing-medium`   |
| `--mx-space-lg`   | `24px`  | `--spacing-large`    |
| `--mx-space-xl`   | `32px`  | `--spacing-larger`   |
| `--mx-space-2xl`  | `48px`  | `--spacing-largest`  |

The 4.x scale is already neutral (a 4px grid), so the values stay. The 4.x per-device copies (`--t-spacing-*`,
`--m-spacing-*`) are dropped: only `--m-spacing-large` differs (16px instead of 24px). Atlas Legacy keeps the responsive
spacing helpers.

### Radius and border width

| Token                       | Default                       | 4.x value |
| --------------------------- | ----------------------------- | --------- |
| `--mx-radius-sm`            | `4px`                         | `2px`     |
| `--mx-radius-md`            | `6px`                         | `4px`     |
| `--mx-radius-lg`            | `8px`                         | `8px`     |
| `--mx-radius-full`          | `9999px`                      | new       |
| `--mx-radius-default`       | `var(--mx-radius-md)`         | `4px`     |
| `--mx-border-width-thin`    | `1px`                         | `1px`     |
| `--mx-border-width-medium`  | `2px`                         | `2px`     |
| `--mx-border-width-thick`   | `3px`                         | `3px`     |
| `--mx-border-width-default` | `var(--mx-border-width-thin)` | `1px`     |

`--mx-radius-default` is meant to be the one value a design system sets to round everything (shadcn/ui's `--radius`).
That only holds if components read it rather than a fixed step. Step 5 of the Atlas Legacy plan lists, per component,
which radius token it reads, and checks the claim with real widgets before the docs make it.
`--mx-radius-full` is for pills and avatars, which badges and images need.

### Shadow

| Token            | Default                                                                          |
| ---------------- | -------------------------------------------------------------------------------- |
| `--mx-shadow-sm` | `0 1px 2px 0 var(--mx-shadow-color)`                                             |
| `--mx-shadow-md` | `0 4px 6px -1px var(--mx-shadow-color), 0 2px 4px -2px var(--mx-shadow-color)`   |
| `--mx-shadow-lg` | `0 10px 15px -3px var(--mx-shadow-color), 0 4px 6px -4px var(--mx-shadow-color)` |

A shadow token is a complete `box-shadow` value, as in every system compared below and the W3C `shadow` type. Atlas 4
split it into offsets (`--shadow-small`) and a color (`--shadow-color`), which a design system with layered shadows
cannot fill.

### Typography

A size scale, and heading tokens that point at a step of it. The visual hierarchy can then change without changing
which heading level the page uses.

| Token                                      | Default                                                                                      | 4.x value                      |
| ------------------------------------------ | -------------------------------------------------------------------------------------------- | ------------------------------ |
| `--mx-font-family`                         | `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif` | same                           |
| `--mx-font-family-heading`                 | `var(--mx-font-family)`                                                                      | new                            |
| `--mx-font-family-mono`                    | `ui-monospace, SFMono-Regular, Menlo, Consolas, monospace`                                   | new                            |
| `--mx-font-size-sm`                        | `12px`                                                                                       | `12px` (small)                 |
| `--mx-font-size-md`                        | `14px`                                                                                       | `14px` (default)               |
| `--mx-font-size-lg`                        | `16px`                                                                                       | new                            |
| `--mx-font-size-xl`                        | `18px`                                                                                       | `18px` (large)                 |
| `--mx-font-size-2xl`                       | `20px`                                                                                       | new                            |
| `--mx-font-size-3xl`                       | `24px`                                                                                       | new                            |
| `--mx-font-size-4xl`                       | `32px`                                                                                       | new                            |
| `--mx-font-size-heading-1` to `-heading-6` | `var(--mx-font-size-4xl)`, `-3xl`, `-2xl`, `-xl`, `-lg`, `-md`                               | 34, 26, 24, 16, 14, 12 px      |
| `--mx-font-weight-light`                   | `300`                                                                                        | same                           |
| `--mx-font-weight-normal`                  | `400`                                                                                        | same                           |
| `--mx-font-weight-semibold`                | `600`                                                                                        | same                           |
| `--mx-font-weight-bold`                    | `700`                                                                                        | same                           |
| `--mx-font-weight-heading`                 | `var(--mx-font-weight-semibold)`                                                             | same                           |
| `--mx-line-height`                         | `1.5`                                                                                        | `1.428571429`                  |
| `--mx-line-height-heading`                 | `1.25`                                                                                       | new (Bootstrap's `1.1` in 4.x) |

`heading-1` to `heading-6` are what the Text widget renders, so the names match a Mendix concept, but they hold no
value of their own. A theme that wants smaller headings moves them along the scale. The 4.x heading sizes were not
monotonic (`h4` was 16px, smaller than the 18px large text); the scale is. Full text styles, a size, weight and line
height that belong together (Material's display, title, body, label), are open question 22.

### Platform constants

`--mx-breakpoint-xs`, `-sm`, `-md`, `-lg`, `-xl`, `-2xl`: 480, 576, 768, 992, 1200 and 1400 px, set from the Sass
`$screen-*` values. They are not themeable. A media query cannot read a custom property, so changing one would not move
a breakpoint; the Sass value moves it. They are exposed so that widgets and the Screen width design property can read
the same numbers (as a maximum width). Documented as constants, apart from the themeable tokens.

### Layout and app shell

The layouts need about 41 variables (WC-3573 spike). The proposed tokens cover them in two groups.

`--mx-layout-*`, the content area. The suffix is the breakpoint up to which the value applies, the same names as
`--mx-breakpoint-*`. Atlas 4 called these phone and tablet, but what matters is the width, not the device:

| Token                    | Applies            | Default | 4.x name             |
| ------------------------ | ------------------ | ------- | -------------------- |
| `--mx-layout-padding`    | from `lg` (992px)  | `24px`  | `--layout-spacing`   |
| `--mx-layout-padding-md` | `md` to `lg`       | `24px`  | `--t-layout-spacing` |
| `--mx-layout-padding-sm` | below `md` (768px) | `16px`  | `--m-layout-spacing` |

Each is a `padding` shorthand. The 12 per-side variables of 4.x are dropped; a theme that wants different sides writes
`--mx-layout-padding: 24px 32px`. Whether this is a density setting rather than a width is open question 23.

`--mx-shell-*`, the bars around the content. "Shell" follows Carbon's UI shell and the app-shell pattern: the header,
side navigation and frame of an app. Tokens are named by region, `sidebar` or `topbar`, so a designer can predict what
a token changes without knowing the layout:

| Token                             | Use                                   | Default                                                       |
| --------------------------------- | ------------------------------------- | ------------------------------------------------------------- |
| `--mx-shell-{region}-bg`          | Bar background                        | `var(--mx-color-surface-container)`                           |
| `--mx-shell-{region}-bg-hover`    | Item background on hover              | `var(--mx-color-surface-subtle)`                              |
| `--mx-shell-{region}-bg-active`   | Current item background               | `var(--mx-color-selected-bg)`                                 |
| `--mx-shell-{region}-text`        | Item text and icons                   | `var(--mx-color-text-muted)`                                  |
| `--mx-shell-{region}-text-hover`  | Item text on hover                    | `var(--mx-color-text)`                                        |
| `--mx-shell-{region}-text-active` | Current item text                     | `var(--mx-color-selected-text)`                               |
| `--mx-shell-{region}-text-muted`  | Section labels, sub items             | `var(--mx-color-text-subtle)`                                 |
| `--mx-shell-{region}-title`       | App name                              | `var(--mx-color-text-heading)`                                |
| `--mx-shell-{region}-border`      | Lines between items                   | `var(--mx-color-border)`                                      |
| `--mx-shell-{region}-edge`        | Border toward the content (shorthand) | `var(--mx-border-width-default) solid var(--mx-color-border)` |

Atlas 4.6 keyed these by role instead: a primary bar (full length, carries the app's identity) and a secondary bar, with
each layout deciding which region plays which role. That existed for the dark primary bar of Atlas Neutral, which is
Atlas look and moves to Atlas Legacy. Atlas Core 5 draws both bars the same, so the role indirection is not needed in
core. Atlas Legacy keeps the 4.6 roles and sets the region tokens per layout (see How Atlas Legacy maps the 4.x names).

| Token                                | Default   | 4.x name                          |
| ------------------------------------ | --------- | --------------------------------- |
| `--mx-shell-sidebar-width`           | `232px`   | `--navsidebar-width-open`         |
| `--mx-shell-sidebar-width-collapsed` | `52px`    | `--navsidebar-width-closed`       |
| `--mx-shell-sidebar-duration`        | `250ms`   | `--navsidebar-animation-duration` |
| `--mx-shell-sidebar-easing`          | `ease-in` | `--navsidebar-animation-function` |
| `--mx-shell-topbar-height`           | `48px`    | `--topbar-minimalheight`          |
| `--mx-shell-topbar-height-sm`        | `45px`    | `--m-header-height`               |
| `--mx-shell-logo-width`              | `32px`    | `--brand-logo-width`              |
| `--mx-shell-logo-height`             | `32px`    | `--brand-logo-height`             |

The logo tokens are the size of the logo slot in the shell, a layout dimension. The logo itself is a brand asset and is
not a token: it comes from the `AppInfo` snippet (the app's `logo.svg` or the navigation profile's app icon).

The client sets `--sidebar-size` on side regions. It stays as it is: it belongs to the platform, not to the theme.

The rest of what the layouts read stays a component token in Atlas Core: item padding, font sizes and icon sizes of the
navigation widgets (`--navigation-*`, `--navsidebar-*`, `--navtopbar-*`), and the phone header (`--m-header-*`).

### Count

96 of the 407 variables in `_theme-default.scss` map to a semantic token. About 145 tokens in total, plus the generated
palette scales, against 407 today. A design system that sets the 5 role fills and their text, the surface and text colors, the radius
and the font family restyles all of Atlas Core.

## Comparison with other systems

| Concept           | shadcn/ui                                | Material 3                                                          | Radix Themes                            | Open Props                     | Proposed                                                        | Followed or deviated, why                                                                                                                                                                              |
| ----------------- | ---------------------------------------- | ------------------------------------------------------------------- | --------------------------------------- | ------------------------------ | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Prefix            | none                                     | `--md-sys-`                                                         | none                                    | none                           | `--mx-`                                                         | Followed Material, Bootstrap (`--bs-`) and Carbon (`--cds-`): Atlas sits under another system and must not collide                                                                                     |
| Primary fill      | `--primary`                              | `--md-sys-color-primary`                                            | `--accent-9`                            | none                           | `--mx-color-action-primary-bg`                                  | Followed shadcn/ui and Material                                                                                                                                                                        |
| Text on fill      | `--primary-foreground`                   | `--md-sys-color-on-primary`                                         | `--accent-contrast`                     | none                           | `--mx-color-action-primary-text`                                | Deviated: a `-text` sibling of `-bg` instead of an `on-` prefix, so the pair sorts together and the name says it is a text color (Grammar)                                                             |
| Status colors     | `--destructive` only                     | `--md-sys-color-error` only                                         | any scale                               | color scales                   | `--mx-color-status-{success,warning,danger}-*`                  | Deviated: Studio Pro's button styles and the design properties offer success, warning and danger. `danger` matches Bootstrap and Atlas 4. The `status` family in the name separates them from emphasis |
| Role meaning      | Implied by name                          | Documented per role (primary = key components)                      | Accent and gray only                    | none                           | Defined per family: action, status, selection                   | Followed Material in writing down what each role is for, after review feedback that `primary` alone can mean brand, action priority or selection                                                       |
| Selection         | `--accent` (also hover)                  | `secondary-container`                                               | accent steps 3 to 5                     | none                           | `--mx-color-selected-bg`, `-text`, `-indicator`                 | Deviated: a family of its own, so selection can stay quiet when primary is loud. Same split as Carbon (`$layer-selected`)                                                                              |
| Tinted background | `--accent`, `--muted`                    | `primary-container`, `on-primary-container`                         | steps 3 to 5                            | none                           | `-subtle-bg`, `-subtle-text`                                    | Followed Bootstrap 5.3 (`--bs-primary-bg-subtle`). `container` is a Material term that clashes with Mendix containers                                                                                  |
| Hover, pressed    | none (opacity at use)                    | state layers (opacity)                                              | steps 4, 5, 10                          | none                           | `-bg-hover`, `-bg-active`                                       | Deviated: Atlas has no utility classes to apply an opacity, and 4.x themes set hover colors explicitly. The formula is only a default (rule 6)                                                         |
| Shade scale       | none                                     | tonal palettes, not tokens                                          | 12 steps `-1` to `-12`                  | 13 steps `-0` to `-12`         | 10 steps `-50` to `-900`                                        | Kept Atlas 4 steps: the Shade design property stores them. Same steps as Tailwind                                                                                                                      |
| Layers            | implicit                                 | reference, system, component tokens (`md-ref`, `md-sys`, `md-comp`) | scales, then semantic aliases           | palette only                   | palette, semantic, platform constants, component                | Followed Material's three tiers, plus read-only constants. Deviated in direction: the palette is generated from the role colors, so a theme sets a color once                                          |
| Page, card        | `--background`, `--card`                 | `surface`, `surface-container-*`                                    | `--color-background`, `--color-surface` | none                           | `--mx-color-surface-page`, `-surface-container`                 | Followed Material: one `surface` family with roles. `card` names a component                                                                                                                           |
| Text              | `--foreground`, `--muted-foreground`     | `on-surface`, `on-surface-variant`                                  | `--gray-12`, `--gray-11`                | none                           | `--mx-color-text`, `-text-muted`                                | Deviated: `text` says what it is. Mendix themes are written by app developers, not design-system authors                                                                                               |
| Border            | `--border`, `--input`                    | `outline`, `outline-variant`                                        | `--gray-6`, `--gray-7`                  | none                           | `--mx-color-border`, `-border-strong`                           | Followed shadcn/ui's split of a quiet and a strong border; `strong` is used for inputs                                                                                                                 |
| Focus             | `--ring`                                 | none (state layer)                                                  | `--focus-8`                             | none                           | `--mx-focus-color`, `--mx-focus-*`                              | Followed in substance. `ring` describes one way to draw it                                                                                                                                             |
| Spacing           | Tailwind `--spacing` × n                 | none (in components)                                                | `--space-1` to `-9`                     | `--size-1` to `-15`            | `--mx-space-2xs` to `-2xl`                                      | Deviated: t-shirt sizes, because design properties offer S, M, L (rule 5)                                                                                                                              |
| Radius            | `--radius` with derived sizes            | `shape-corner-small` to `-full`                                     | `--radius-1` to `-6`                    | `--radius-1` to `-6`, `-round` | `--mx-radius-sm` to `-full`, `-default`                         | Followed Material's names and shadcn/ui's single default                                                                                                                                               |
| Shadow            | Tailwind `--shadow-sm` to `-2xl`         | elevation levels 0 to 5                                             | `--shadow-1` to `-6`                    | `--shadow-1` to `-6`           | `--mx-shadow-sm` to `-lg`                                       | Followed: complete values. Three steps because the design property offers three                                                                                                                        |
| Type scale        | Tailwind `--text-sm` to `-9xl`           | display, headline, title, body, label × S/M/L                       | `--font-size-1` to `-9`                 | `--font-size-0` to `-8`        | `--mx-font-size-sm` to `-4xl`, `heading-1` to `-6` on the scale | Followed Tailwind's scale. Headings point at steps, so hierarchy changes without the heading level. Material's text styles are open question 22                                                        |
| App shell         | `--sidebar`, `--sidebar-foreground`, ... | top app bar, navigation drawer tokens                               | none                                    | none                           | `--mx-shell-{sidebar,topbar}-*`                                 | Followed shadcn/ui and Material: tokens per region, with a full color set each. A designer can predict what a token changes without knowing the layout                                                 |

W3C Design Tokens (DTCG format) prescribes no names. It defines types and groups. The proposal is compatible: each
token has one DTCG type (`color`, `dimension`, `fontFamily`, `fontWeight`, `number`, `duration`, `cubicBezier`,
`shadow`), and the grammar maps to groups (`color.action.primary.bg.hover`). A `tokens.json` could
generate the CSS later (open question 9).

## Design properties on the tokens

Decision 10: every design property is expressed in the tokens. Design properties store option names in the model, not
the variables. Changing the `variable` in `design-properties.json` keeps every page as it is.

| Design property (widgets)                                                                        | Option                                  | 4.x variable or class                           | Atlas Core 5                                                                           |
| ------------------------------------------------------------------------------------------------ | --------------------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------------------- |
| Background color (container, data view, layout grid, row, column), Background footer (data view) | Background Primary                      | `--bg-color`, `.background-main`                | `--mx-color-surface-page`                                                              |
|                                                                                                  | Background Secondary                    | `--bg-color-secondary`, `.background-secondary` | `--mx-color-surface-container`                                                         |
|                                                                                                  | Brand Primary, Success, Warning, Danger | `--brand-{role}`, `.background-{role}`          | `--mx-color-{family}-{role}-bg`                                                        |
|                                                                                                  | Brand Secondary                         | `--brand-default`, `.background-default`        | `--mx-color-action-secondary-bg`                                                       |
| Shade (container, data view), Color shade (text)                                                 | 50 to 900                               | `.shade-{n}` on `--brand-{role}-{n}`            | `--mx-palette-{role}-{n}`                                                              |
| Border color (container, column)                                                                 | Default                                 | `--border-color-default`                        | `--mx-color-border`                                                                    |
|                                                                                                  | Primary to Danger                       | `--brand-{role}`                                | `--mx-color-{family}-{role}-bg`                                                        |
| Border width                                                                                     | Thin, Medium, Thick                     | `--border-width-*`                              | `--mx-border-width-*`                                                                  |
| Border radius                                                                                    | Small, Medium, Large                    | `--border-radius-s`, `-m`, `-l`                 | `--mx-radius-sm`, `-md`, `-lg`                                                         |
| Shadow                                                                                           | Small, Medium, Large                    | `.shadow-small` to `-large`                     | `--mx-shadow-sm` to `-lg`                                                              |
| Spacing (widget, row, column)                                                                    | S, M, L, ...                            | `.spacing-*` on `--spacing-*`                   | `--mx-space-*`                                                                         |
| Item gap, Column gap, Row gap, Default item gap                                                  | Small, Medium, Large                    | `--spacing-small` to `-large`                   | `--mx-space-sm` to `-lg`                                                               |
| Screen width (form)                                                                              | S to XXL                                | `--screen-*`                                    | `--mx-breakpoint-*`                                                                    |
| Color (text, Combo box)                                                                          | Header color                            | `--font-color-header`, `.text-header`           | `--mx-color-text-heading`                                                              |
|                                                                                                  | Detail color                            | `--font-color-detail`, `.text-detail`           | `--mx-color-text-muted`                                                                |
|                                                                                                  | Default                                 | `--font-color-default`, `.text-default`         | `--mx-color-text`                                                                      |
|                                                                                                  | Contrast                                | `--font-color-contrast`, `.text-white`          | `--mx-color-text-inverse`                                                              |
|                                                                                                  | Brand Primary to Danger                 | `--brand-{role}`, `.text-{role}`                | `--mx-color-{family}-{role}-bg`                                                        |
| Size (text)                                                                                      | Small, Large                            | `.text-small`, `.text-large`                    | `--mx-font-size-sm`, `-xl`                                                             |
| Weight (text, button)                                                                            | Light to Bold                           | `.text-light` to `.text-bold`                   | `--mx-font-weight-*`                                                                   |
| Icon color (Image)                                                                               | Brand colors, Link color                | `--brand-{role}`, `--link-color`                | `--mx-color-{family}-{role}-bg`, `--mx-color-text-link`                                |
| Style (label, group box, badge, badge button, progress, switch, slider, ...)                     | Brand Primary to Danger                 | component tokens                                | component tokens on `--mx-color-{family}-{role}-bg`, `--mx-color-{family}-{role}-text` |

Values that are not tokens stay what they are: `--none`, `--flex-*` and `--border-style-*` are fixed values defined in
`core/base/_flex.scss` and `core/widgets/_div-container.scss`.

No design property needs a value that no semantic token can express. So Atlas Legacy needs no `design-properties.json` for
tokens; it may still need one for Atlas-only classes (decision 10), which step 4 of the Atlas Legacy plan decides.

Found while mapping, broken in 4.x:

-   Data view Background footer: Brand Secondary reads `--background-default` and Brand Danger reads `--bg-danger`.
    Neither exists, so both options do nothing.
-   `.btn-info` and `.btn-inverse` read `--btn-info-bg-active`, `--btn-inverse-bg-active`, `--brand-info` and
    `--brand-inverse`, which no file defines.
-   `--groupbox-white-bg` reads `--color-base-600`, which is never generated.
-   `--accordion-header-secondary-bg-hover` reads `---brand-default-hover` (three dashes).

## How Atlas Legacy maps the 4.x names

Atlas Legacy carries the 4.x `:root` block as it is (the values of the last 4.x `_theme-default.scss`, Atlas Neutral since
4.6.0) and adds one line per semantic token that points at its 4.x name:

```scss
// Atlas Legacy: the 4.x names keep their 4.x values
:root {
    --brand-primary: #243b53;
    --font-color-detail: #5b6573;
    --bar-primary-bg: #161c24;
    --shadow-small: 0 2px 4px 0;
    --shadow-color: var(--brand-default-300);
    /* ... all 407 */

    // the semantic tokens follow the 4.x names
    --mx-color-action-primary-bg: var(--brand-primary);
    --mx-color-action-primary-text: var(--font-color-contrast);
    --mx-color-action-primary-bg-hover: var(--brand-primary-hover);
    --mx-color-text-muted: var(--font-color-detail);
    --mx-shadow-sm: var(--shadow-small) var(--shadow-color);
    --mx-layout-padding: var(--layout-spacing);
    /* ... one per semantic token */
}

// the 4.6 bar roles: each layout says which region is primary
.layout-atlas-sidebar {
    --mx-shell-sidebar-bg: var(--sidebar-bg, var(--bar-primary-bg));
    --mx-shell-topbar-bg: var(--topbar-bg, var(--bar-secondary-bg));
    /* ... every --mx-shell-{region}-* */
}
.layout-atlas-default {
    --mx-shell-topbar-bg: var(--topbar-bg, var(--bar-primary-bg));
    --mx-shell-sidebar-bg: var(--sidebar-bg, var(--bar-secondary-bg));
}
```

The layout class names are illustrative; Legacy uses the ones the 4.6 layouts set.

| Rule                                                                  | Why                                                                                                                                                                                                                                              |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| The new names read the old names. The old names never read a new name | Existing themes set the old names. With this direction, a theme that sets `--brand-primary` moves Atlas Core, Atlas Legacy and every widget that reads `--mx-color-action-primary-bg`. No cycles are possible                                    |
| Legacy defines the component tokens, with their 4.x values            | Atlas Core 5 defines none of them (S2). Legacy restores the 4.x look of each component exactly                                                                                                                                                   |
| Dropped names keep their 4.x value in Legacy                          | Themes and widgets that read them keep working with Legacy installed                                                                                                                                                                             |
| The shade scales stay generated from the role color                   | `--brand-primary-300` and `--mx-palette-primary-300` are both generated in Legacy; both follow the theme                                                                                                                                         |
| A theme on Atlas Legacy sets the 4.x names                            | A theme that sets `--mx-color-action-primary-bg` directly moves Atlas Core and widgets, but not Legacy's copied rules, which read `--brand-primary`. The migration guide says: on Legacy, set the 4.x names; leave Legacy, then set the new ones |
| Sass themes (decision 15) keep setting the Sass names                 | Legacy's own Sass mappings turn them into the 4.x CSS names; the lines above carry them on to the new tokens                                                                                                                                     |

Both modules write `:root`. Which one wins depends on module order (Atlas Legacy plan, S5: Atlas Legacy compiles right
after Atlas Core). Proposal: Atlas Core 5 declares its token defaults inside a
cascade layer, `@layer mx-tokens { :root { ... } }`. Any declaration outside a layer wins over it, whatever the order:
Atlas Legacy, a theme, or a design system's stylesheet. The theme still compiles last, so it wins over Atlas Legacy.
Open question 3.

## Open questions for the review with the widget teams

| #   | Question                                                                                         | Note                                                                                                                                                                                                                                                                                                                                                                                                                   |
| --- | ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Prefix `--mx-` or `--atlas-`?                                                                    | `--mx-` says "Mendix platform", which fits tokens that every pluggable widget reads, from any vendor, and survives a split into a tokens module. `--atlas-` ties them to this module. Not found in Atlas, web-widgets or the appdev client checkout; the client team should confirm it does not reserve `--mx-`                                                                                                        |
| 2   | `info` as a sixth role?                                                                          | Studio Pro's Button style offers Info and Inverse. Atlas 4 derived both from primary (`-300`, `-400`) and the design properties do not offer them. Proposal: no role; `--btn-info-*` and `--btn-inverse-*` stay component tokens on primary                                                                                                                                                                            |
| 3   | Core token defaults in a cascade layer?                                                          | Solves module order for tokens. Every browser Mendix 11 supports has `@layer`. Needs a check that Studio Pro's Sass compiler passes `@layer` through. Only the token `:root` would be layered, not the rules                                                                                                                                                                                                           |
| 4   | Label and button variants: core or Legacy?                                                       | Decision 14 lists `label-*` and button variants as look classes for Legacy. Decision 10 keeps design properties in core, and the Label Style design property and Studio Pro's Button style property set those classes. Proposal: core keeps neutral `label-*` and `btn-*` on the role tokens, Legacy its 4.x look                                                                                                      |
| 5   | Base font size 14px or 16px?                                                                     | 16px is the browser default and what Tailwind and Material body text start from. 14px is the 4.x size and denser. Proposal: 14px, because Mendix apps are mostly dense business screens                                                                                                                                                                                                                                |
| 6   | Does Atlas Core 5 keep old names that widgets read, for one major?                               | web-widgets reads 64 of the 407 names, most often `--brand-primary` (145 uses), `--spacing-small` (81), `--gray-lighter` (39), `--bg-color-secondary` (37), `--grid-border-color` (31). Without Legacy, a widget without fallbacks loses those values. Since S2 Atlas Core defines none of them, so this applies to every app on Atlas Core only. Option: widgets move to `--mx-*` with literal fallbacks before 5.0.0 |
| 7   | Do pluggable widgets read component tokens, or only semantic ones?                               | Proposal: only semantic tokens, plus tokens the widget defines itself (`--dg-*` for Data Widgets, decision 4 of the main plan). Component tokens such as `--btn-*` belong to Atlas Core's widgets                                                                                                                                                                                                                      |
| 8   | Per-region pins (`--sidebar-bg`, `--topbar-bg`, `--navsidebar-color`, `--navigation-color`, ...) | 4.6 reads them as optional overrides on top of the bar roles. Proposal: Atlas Core 5 reads only `--mx-shell-{sidebar,topbar}-*`, which are per region already. The pins and the 4.6 role chains move to Legacy                                                                                                                                                                                                         |
| 9   | Ship a DTCG `tokens.json` as the source?                                                         | Lets design tools (Figma variables, Style Dictionary) import the names. Not needed for 5.0.0                                                                                                                                                                                                                                                                                                                           |
| 10  | Motion and z-index tokens?                                                                       | Only the sidebar animation has a value today, kept as a shell token. Generic `--mx-duration-*`, `--mx-easing-*` and `--mx-z-*` (dialogs, pop-ups, toasts) are likely needed by widgets; not proposed until a widget needs them                                                                                                                                                                                         |
| 11  | Dark mode                                                                                        | Out of scope for 5.0.0, but the names allow it: a dark theme sets the same semantic tokens under a selector and swaps `--mx-palette-light` and `-dark`. Nothing in a semantic name says light or dark. The contrast contract applies to the dark set as well                                                                                                                                                           |
| 12  | What do `primary` and `secondary` mean, and is `secondary` useful to every team?                 | Proposed in Color: the highest and the lower emphasis of an action, in the `action` family. Not brand, not selection, not status. `secondary` keeps Atlas 4's `brand-default` and the Brand Secondary label; the test checks whether teams use it or reach for a neutral instead                                                                                                                                       |
| 13  | Are status roles distinct from action roles?                                                     | Proposed: yes, as the `status` family. They have fills only for Studio Pro's button styles. A destructive action is `status-danger`, a successful save is `action-primary`                                                                                                                                                                                                                                             |
| 14  | Selection: a family of its own, and its default                                                  | Proposed: `--mx-color-selected-*`, default a tint of primary (grey with the neutral defaults). Alternative: a neutral default, independent of primary. Ask the widget teams which their selected rows and tabs need                                                                                                                                                                                                    |
| 15  | Which contrast guarantees apply, and who checks them?                                            | Proposed in Contrast contract: AA for every text pair in every state, 3:1 for borders and focus, disabled exempt. Open: does the check script fail a theme build or only warn, and is AAA a goal for any pair                                                                                                                                                                                                          |
| 16  | Where are the boundaries between palette, semantic, constants and component tokens?              | Proposed in Token layers, with a stability promise per layer. Open: whether the Shade design property should move off the palette in a later major                                                                                                                                                                                                                                                                     |
| 17  | Is every status understandable without color?                                                    | Rule 11 says so. Open: audit the built-in widgets (validation messages, labels, alerts) for an icon or text and the right ARIA, as part of step 4 of the Atlas Legacy plan. Check in grayscale                                                                                                                                                                                                                         |
| 18  | Forced-colors and high-contrast modes                                                            | Windows forced colors replaces every token color. Open: which components need `@media (forced-colors: active)` rules (focus, selection, borders drawn as backgrounds), and whether a high-contrast token set is worth shipping                                                                                                                                                                                         |
| 19  | Mix states in `srgb` or `oklch`?                                                                 | `oklch` keeps hue and perceived lightness steadier. Needs a visual review of hover, active and subtle across a wide range of palettes before the formulas are fixed. Either way a theme can set every state (rule 6)                                                                                                                                                                                                   |
| 20  | Which tokens are stable public API?                                                              | Proposed in Token layers: semantic tokens and constants are public and change only in a major; palette tokens are internal; component tokens belong to their module. Needs agreement with the widget teams before widgets read them                                                                                                                                                                                    |
| 21  | How do names stay aligned across CSS, design properties, widget docs and design tools?           | One source (the DTCG `tokens.json` of question 9) would generate the CSS, the docs table and a Figma variables file. Renaming the "Brand ..." labels in Studio Pro is a separate decision with its own model migration                                                                                                                                                                                                 |
| 22  | Full text styles?                                                                                | A text style ties size, weight and line height together (Material's display, title, body, label). Would let a theme change "body" in one place. Not proposed yet; the test shows whether the size scale is enough                                                                                                                                                                                                      |
| 23  | Layout padding: width or density?                                                                | Proposed: named by breakpoint (`-sm`, `-md`). Alternative: a density setting (`compact`, `comfortable`) that also sets item padding. Ask designers which decision they actually make                                                                                                                                                                                                                                   |

## Review

Before anything uses the names, a short naming and usage test with designers, app developers and the widget teams.
Participants get the token list without guidance and do realistic tasks. The test notes where they hesitate or pick
the wrong role. Half of them get this plan's names (A), half a flat variant without families (B:
`--mx-color-primary`, `--mx-color-on-primary`, `--mx-color-background`), to see whether the families help.

| Task                                   | Expected tokens                                                                                                                      |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Theme this app with our brand          | `--mx-color-action-primary-bg`, `--mx-color-action-primary-text`, shell tokens, `--mx-font-family`, `--mx-radius-default`            |
| Add a selected row                     | `--mx-color-selected-bg`, `--mx-color-selected-text`                                                                                 |
| Style a warning message                | `--mx-color-status-warning-subtle-bg`, `--mx-color-status-warning-subtle-text`                                                       |
| Make a button accessible               | `--mx-color-action-primary-text` against `-hover` and `-active`, `--mx-focus-color`, the contrast contract                           |
| Change the sidebar but not the top bar | `--mx-shell-sidebar-*`. In B: shell tokens keyed by role (`--mx-shell-primary-*`), to see whether region names are easier to predict |
| Switch to dark mode                    | The same semantic tokens set under a selector, the palette ends swapped                                                              |

The highest-impact decisions go first: open questions 12 to 17, then the prefix (1) and the stable API (20). The rest can follow in the PR
review. The result of the test goes into this plan before Atlas Core is moved onto the tokens.

## Mapping of the 4.x variables

Every variable in `atlas_core/web/themes/_theme-default.scss`, in file order. Values are the 4.x values Atlas Legacy
carries.

| Fate                                        | Count | Meaning                                                                                                                 |
| ------------------------------------------- | ----- | ----------------------------------------------------------------------------------------------------------------------- |
| New name (`--mx-*`)                         | 96    | Semantic token (3 of them palette: `--gray`, `--color-base`, `--color-contrast`). Legacy sets the token to the 4.x name |
| Component token, stays in Atlas Core        | 180   | Same name in core 5, default rewritten on `--mx-*` tokens. Legacy sets the 4.x value                                    |
| Component token, moves to Atlas Web Content | 33    | Building blocks own their styling (decision 12): alerts, wizard, hero header                                            |
| Component token, moves to the widget        | 34    | Timeline and Accordion are pluggable widgets                                                                            |
| Dropped                                     | 64    | Not defined by Atlas Core 5. Legacy keeps the name and its 4.x value                                                    |

Generated, not in the file: `--brand-{primary,success,warning,danger}-{50..900}` become `--mx-palette-{role}-{50..900}`,
`--brand-default-{n}` becomes `--mx-palette-secondary-{n}`, `--gray-{n}` becomes `--mx-palette-neutral-{n}`.

The tokens `--mx-color-{family}-{role}-text`, `-active`, `-subtle`, `--mx-color-selected-*`, `--mx-color-surface-subtle`, `-surface-disabled`,
`-text-subtle`, `-text-disabled`, `-border-strong`, `-focus`, `--mx-focus-width`, `--mx-radius-full`,
`--mx-font-family-heading`, `-mono` and `--mx-line-height-heading` have no single 4.x name. Legacy sets them from the
closest 4.x value: for example `--mx-color-action-primary-text: var(--font-color-contrast)`,
`--mx-color-border-strong: var(--form-input-border-hover-color)`, `--mx-focus-color: var(--form-input-border-focus-color)`,
`--mx-color-text-subtle: var(--form-input-placeholder-color)`, `--mx-color-surface-subtle: var(--grid-bg-hover)`,
`--mx-color-action-primary-subtle-bg: var(--brand-primary-50)`, `--mx-color-selected-bg: var(--grid-bg-selected)`,
`--mx-color-selected-text: var(--grid-selected-color)`, `--mx-color-selected-bg-hover: var(--grid-bg-selected-hover)`.

#### Brand Colors

| 4.x variable      | 4.x value                                              | Atlas Core 5                     | Note                                      |
| ----------------- | ------------------------------------------------------ | -------------------------------- | ----------------------------------------- |
| `--brand-primary` | `#243b53`                                              | `--mx-color-action-primary-bg`   |                                           |
| `--brand-success` | `#2f6b4a`                                              | `--mx-color-status-success-bg`   |                                           |
| `--brand-warning` | `#8a5a00`                                              | `--mx-color-status-warning-bg`   |                                           |
| `--brand-danger`  | `#a8322d`                                              | `--mx-color-status-danger-bg`    |                                           |
| `--brand-default` | `color-mix(in srgb, var(--brand-primary) 5%, #e7e7e9)` | `--mx-color-action-secondary-bg` | Design properties call it Brand Secondary |
| `--gray`          | `#B8BABF`                                              | `--mx-palette-neutral`           | Base of the generated neutral scale       |

#### Base and contrast colors

| 4.x variable       | 4.x value | Atlas Core 5         | Note                              |
| ------------------ | --------- | -------------------- | --------------------------------- |
| `--color-base`     | `#fff`    | `--mx-palette-light` | Light end of the generated shades |
| `--color-contrast` | `#000`    | `--mx-palette-dark`  | Dark end of the generated shades  |

#### Hover Color Variants

| 4.x variable            | 4.x value                                             | Atlas Core 5                           | Note |
| ----------------------- | ----------------------------------------------------- | -------------------------------------- | ---- |
| `--brand-default-hover` | `var(--brand-default-100)`                            | `--mx-color-action-secondary-bg-hover` |      |
| `--brand-primary-hover` | `color-mix(in srgb, var(--brand-primary), white 12%)` | `--mx-color-action-primary-bg-hover`   |      |
| `--brand-success-hover` | `var(--brand-success-700)`                            | `--mx-color-status-success-bg-hover`   |      |
| `--brand-warning-hover` | `var(--brand-warning-700)`                            | `--mx-color-status-warning-bg-hover`   |      |
| `--brand-danger-hover`  | `var(--brand-danger-700)`                             | `--mx-color-status-danger-bg-hover`    |      |

#### Brand logo

| 4.x variable          | 4.x value                                                                        | Atlas Core 5             | Note                                                                                                     |
| --------------------- | -------------------------------------------------------------------------------- | ------------------------ | -------------------------------------------------------------------------------------------------------- |
| `--brand-logo-height` | `32px`                                                                           | `--mx-shell-logo-height` |                                                                                                          |
| `--brand-logo-width`  | `32px`                                                                           | `--mx-shell-logo-width`  |                                                                                                          |
| `--brand-gradient`    | `linear-gradient(to bottom, var(--brand-primary-900), var(--brand-primary-700))` | Dropped                  | Atlas look. Only the `.background-brand-gradient` helper reads it, no design property. Legacy keeps both |

#### Default Font Size & Color

| 4.x variable            | 4.x value           | Atlas Core 5              | Note |
| ----------------------- | ------------------- | ------------------------- | ---- |
| `--font-size-default`   | `14px`              | `--mx-font-size-md`       |      |
| `--font-color-default`  | `var(--gray-900)`   | `--mx-color-text`         |      |
| `--font-color-contrast` | `var(--color-base)` | `--mx-color-text-inverse` |      |

#### Global Border

| 4.x variable              | 4.x value                                                       | Atlas Core 5                | Note                                                                                      |
| ------------------------- | --------------------------------------------------------------- | --------------------------- | ----------------------------------------------------------------------------------------- |
| `--border-color-default`  | `#e1e5ea`                                                       | `--mx-color-border`         |                                                                                           |
| `--border-radius-s`       | `2px`                                                           | `--mx-radius-sm`            |                                                                                           |
| `--border-radius-m`       | `4px`                                                           | `--mx-radius-md`            |                                                                                           |
| `--border-radius-l`       | `8px`                                                           | `--mx-radius-lg`            |                                                                                           |
| `--border-radius-default` | `var(--border-radius-m)`                                        | `--mx-radius-default`       |                                                                                           |
| `--border-width-thin`     | `1px`                                                           | `--mx-border-width-thin`    |                                                                                           |
| `--border-width-medium`   | `2px`                                                           | `--mx-border-width-medium`  |                                                                                           |
| `--border-width-thick`    | `3px`                                                           | `--mx-border-width-thick`   |                                                                                           |
| `--border-width-default`  | `var(--border-width-thin)`                                      | `--mx-border-width-default` |                                                                                           |
| `--border-default`        | `var(--border-width-default) solid var(--border-color-default)` | Dropped                     | Shorthand. Components compose it from `--mx-border-width-default` and `--mx-color-border` |

#### Focus indicators for accessibility

| 4.x variable             | 4.x value                                        | Atlas Core 5        | Note                                                                            |
| ------------------------ | ------------------------------------------------ | ------------------- | ------------------------------------------------------------------------------- |
| `--focus-outline`        | `2px solid var(--form-input-border-focus-color)` | Dropped             | Shorthand. Components compose it from `--mx-focus-width` and `--mx-focus-color` |
| `--focus-outline-offset` | `-2px`                                           | `--mx-focus-offset` |                                                                                 |

#### Navigation bars

| 4.x variable                   | 4.x value                               | Atlas Core 5                      | Note                                                                                         |
| ------------------------------ | --------------------------------------- | --------------------------------- | -------------------------------------------------------------------------------------------- |
| `--bar-primary-bg`             | `#161c24`                               | `--mx-shell-{region}-bg`          | Region per layout: sidebar in `Atlas_SideBar`, top bar in `Atlas_Default` and `Atlas_TopBar` |
| `--bar-primary-bg-hover`       | `#1f2732`                               | `--mx-shell-{region}-bg-hover`    | Region per layout: sidebar in `Atlas_SideBar`, top bar in `Atlas_Default` and `Atlas_TopBar` |
| `--bar-primary-bg-active`      | `#232c38`                               | `--mx-shell-{region}-bg-active`   | Region per layout: sidebar in `Atlas_SideBar`, top bar in `Atlas_Default` and `Atlas_TopBar` |
| `--bar-primary-color`          | `#c9d1da`                               | `--mx-shell-{region}-text`        | Region per layout: sidebar in `Atlas_SideBar`, top bar in `Atlas_Default` and `Atlas_TopBar` |
| `--bar-primary-color-hover`    | `#ffffff`                               | `--mx-shell-{region}-text-hover`  | Region per layout: sidebar in `Atlas_SideBar`, top bar in `Atlas_Default` and `Atlas_TopBar` |
| `--bar-primary-color-active`   | `#ffffff`                               | `--mx-shell-{region}-text-active` | Region per layout: sidebar in `Atlas_SideBar`, top bar in `Atlas_Default` and `Atlas_TopBar` |
| `--bar-primary-sub-color`      | `#7d8896`                               | `--mx-shell-{region}-text-muted`  | Region per layout: sidebar in `Atlas_SideBar`, top bar in `Atlas_Default` and `Atlas_TopBar` |
| `--bar-primary-title-color`    | `#ffffff`                               | `--mx-shell-{region}-title`       | Region per layout: sidebar in `Atlas_SideBar`, top bar in `Atlas_Default` and `Atlas_TopBar` |
| `--bar-primary-border-color`   | `rgba(255, 255, 255, 0.12)`             | `--mx-shell-{region}-border`      | Region per layout: sidebar in `Atlas_SideBar`, top bar in `Atlas_Default` and `Atlas_TopBar` |
| `--bar-primary-edge`           | `none`                                  | `--mx-shell-{region}-edge`        | Region per layout: sidebar in `Atlas_SideBar`, top bar in `Atlas_Default` and `Atlas_TopBar` |
| `--bar-secondary-bg`           | `var(--color-base)`                     | `--mx-shell-{region}-bg`          | Region per layout: top bar in `Atlas_SideBar`, sidebar in `Atlas_Default`                    |
| `--bar-secondary-bg-hover`     | `var(--brand-default-100)`              | `--mx-shell-{region}-bg-hover`    | Region per layout: top bar in `Atlas_SideBar`, sidebar in `Atlas_Default`                    |
| `--bar-secondary-bg-active`    | `var(--brand-primary-50)`               | `--mx-shell-{region}-bg-active`   | Region per layout: top bar in `Atlas_SideBar`, sidebar in `Atlas_Default`                    |
| `--bar-secondary-color`        | `var(--font-color-default)`             | `--mx-shell-{region}-text`        | Region per layout: top bar in `Atlas_SideBar`, sidebar in `Atlas_Default`                    |
| `--bar-secondary-color-hover`  | `var(--font-color-default)`             | `--mx-shell-{region}-text-hover`  | Region per layout: top bar in `Atlas_SideBar`, sidebar in `Atlas_Default`                    |
| `--bar-secondary-color-active` | `var(--brand-primary-900)`              | `--mx-shell-{region}-text-active` | Region per layout: top bar in `Atlas_SideBar`, sidebar in `Atlas_Default`                    |
| `--bar-secondary-sub-color`    | `var(--font-color-detail)`              | `--mx-shell-{region}-text-muted`  | Region per layout: top bar in `Atlas_SideBar`, sidebar in `Atlas_Default`                    |
| `--bar-secondary-title-color`  | `var(--font-color-header)`              | `--mx-shell-{region}-title`       | Region per layout: top bar in `Atlas_SideBar`, sidebar in `Atlas_Default`                    |
| `--bar-secondary-border-color` | `var(--border-color-default)`           | `--mx-shell-{region}-border`      | Region per layout: top bar in `Atlas_SideBar`, sidebar in `Atlas_Default`                    |
| `--bar-secondary-edge`         | `1px solid var(--border-color-default)` | `--mx-shell-{region}-edge`        | Region per layout: top bar in `Atlas_SideBar`, sidebar in `Atlas_Default`                    |

#### Topbar

| 4.x variable             | 4.x value | Atlas Core 5               | Note |
| ------------------------ | --------- | -------------------------- | ---- |
| `--topbar-minimalheight` | `48px`    | `--mx-shell-topbar-height` |      |

#### Topbar mobile

| 4.x variable            | 4.x value                                             | Atlas Core 5                         | Note                                                           |
| ----------------------- | ----------------------------------------------------- | ------------------------------------ | -------------------------------------------------------------- |
| `--m-header-height`     | `45px`                                                | `--mx-shell-topbar-height-sm`        |                                                                |
| `--m-header-bg`         | `var(--topbar-bg, var(--bar-primary-bg))`             | Component token, stays in Atlas Core | Phone header. Default reads the `--mx-shell-{region}-*` tokens |
| `--m-header-color`      | `var(--topbar-color, var(--bar-primary-color-hover))` | Component token, stays in Atlas Core | Phone header. Default reads the `--mx-shell-{region}-*` tokens |
| `--m-header-title-size` | `16px`                                                | Component token, stays in Atlas Core | Phone header. Default reads the `--mx-shell-{region}-*` tokens |

#### Background Colors

| 4.x variable           | 4.x value | Atlas Core 5                   | Note                                    |
| ---------------------- | --------- | ------------------------------ | --------------------------------------- |
| `--bg-color`           | `#eef1f4` | `--mx-color-surface-page`      | Design properties: Background Primary   |
| `--bg-color-secondary` | `#ffffff` | `--mx-color-surface-container` | Design properties: Background Secondary |

#### Default Link Color

| 4.x variable         | 4.x value                  | Atlas Core 5                 | Note |
| -------------------- | -------------------------- | ---------------------------- | ---- |
| `--link-color`       | `var(--brand-primary)`     | `--mx-color-text-link`       |      |
| `--link-hover-color` | `var(--brand-primary-400)` | `--mx-color-text-link-hover` |      |

#### Font Family

| 4.x variable         | 4.x value                                                                                    | Atlas Core 5       | Note |
| -------------------- | -------------------------------------------------------------------------------------------- | ------------------ | ---- |
| `--font-family-base` | `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif` | `--mx-font-family` |      |

#### Font Sizes

| 4.x variable        | 4.x value | Atlas Core 5        | Note |
| ------------------- | --------- | ------------------- | ---- |
| `--font-size-large` | `18px`    | `--mx-font-size-xl` |      |
| `--font-size-small` | `12px`    | `--mx-font-size-sm` |      |

#### Font Weights

| 4.x variable             | 4.x value | Atlas Core 5                | Note |
| ------------------------ | --------- | --------------------------- | ---- |
| `--font-weight-light`    | `300`     | `--mx-font-weight-light`    |      |
| `--font-weight-normal`   | `400`     | `--mx-font-weight-normal`   |      |
| `--font-weight-semibold` | `600`     | `--mx-font-weight-semibold` |      |
| `--font-weight-bold`     | `700`     | `--mx-font-weight-bold`     |      |

#### Header Font Sizes

| 4.x variable     | 4.x value                  | Atlas Core 5               | Note |
| ---------------- | -------------------------- | -------------------------- | ---- |
| `--font-size-h1` | `34px`                     | `--mx-font-size-heading-1` |      |
| `--font-size-h2` | `26px`                     | `--mx-font-size-heading-2` |      |
| `--font-size-h3` | `24px`                     | `--mx-font-size-heading-3` |      |
| `--font-size-h4` | `16px`                     | `--mx-font-size-heading-4` |      |
| `--font-size-h5` | `var(--font-size-default)` | `--mx-font-size-heading-5` |      |
| `--font-size-h6` | `12px`                     | `--mx-font-size-heading-6` |      |

#### Header Font Weight

| 4.x variable           | 4.x value                     | Atlas Core 5               | Note |
| ---------------------- | ----------------------------- | -------------------------- | ---- |
| `--font-weight-header` | `var(--font-weight-semibold)` | `--mx-font-weight-heading` |      |

#### Line Height

| 4.x variable         | 4.x value     | Atlas Core 5       | Note |
| -------------------- | ------------- | ------------------ | ---- |
| `--line-height-base` | `1.428571429` | `--mx-line-height` |      |

#### Header Margin

| 4.x variable           | 4.x value   | Atlas Core 5                         | Note                                 |
| ---------------------- | ----------- | ------------------------------------ | ------------------------------------ |
| `--font-header-margin` | `0 0 8px 0` | Component token, stays in Atlas Core | Heading margins (`_typography.scss`) |

#### Font Colors

| 4.x variable          | 4.x value | Atlas Core 5              | Note |
| --------------------- | --------- | ------------------------- | ---- |
| `--font-color-detail` | `#5b6573` | `--mx-color-text-muted`   |      |
| `--font-color-header` | `#1b2330` | `--mx-color-text-heading` |      |

#### Navigation

| 4.x variable                    | 4.x value                        | Atlas Core 5                         | Note               |
| ------------------------------- | -------------------------------- | ------------------------------------ | ------------------ |
| `--navigation-item-height`      | `unset`                          | Component token, stays in Atlas Core | Navigation widgets |
| `--navigation-item-padding`     | `12px`                           | Component token, stays in Atlas Core | Navigation widgets |
| `--navigation-border-radius`    | `var(--border-radius-default)`   | Component token, stays in Atlas Core | Navigation widgets |
| `--navigation-scrollbar-color`  | `var(--gray-300) transparent`    | Component token, stays in Atlas Core | Navigation widgets |
| `--navigation-font-size`        | `var(--font-size-default)`       | Component token, stays in Atlas Core | Navigation widgets |
| `--navigation-sub-font-size`    | `var(--font-size-small)`         | Component token, stays in Atlas Core | Navigation widgets |
| `--navigation-glyph-size`       | `20px`                           | Component token, stays in Atlas Core | Navigation widgets |
| `--navigation-sub-item-padding` | `var(--navigation-item-padding)` | Component token, stays in Atlas Core | Navigation widgets |

#### Sidebar Navigation

| 4.x variable                      | 4.x value                                                     | Atlas Core 5                         | Note               |
| --------------------------------- | ------------------------------------------------------------- | ------------------------------------ | ------------------ |
| `--navsidebar-spacing`            | `0`                                                           | Component token, stays in Atlas Core | Sidebar navigation |
| `--navsidebar-label-indent`       | `calc(var(--navsidebar-width-closed) + var(--spacing-small))` | Component token, stays in Atlas Core | Sidebar navigation |
| `--navsidebar-sub-glyph-size`     | `16px`                                                        | Component token, stays in Atlas Core | Sidebar navigation |
| `--navsidebar-border-radius`      | `0`                                                           | Component token, stays in Atlas Core | Sidebar navigation |
| `--navsidebar-shadow`             | `none`                                                        | Component token, stays in Atlas Core | Sidebar navigation |
| `--navsidebar-font-size`          | `var(--font-size-default)`                                    | Component token, stays in Atlas Core | Sidebar navigation |
| `--navsidebar-sub-font-size`      | `var(--font-size-small)`                                      | Component token, stays in Atlas Core | Sidebar navigation |
| `--navsidebar-glyph-size`         | `20px`                                                        | Component token, stays in Atlas Core | Sidebar navigation |
| `--navsidebar-width-closed`       | `52px`                                                        | `--mx-shell-sidebar-width-collapsed` |                    |
| `--navsidebar-width-open`         | `232px`                                                       | `--mx-shell-sidebar-width`           |                    |
| `--navsidebar-toggle-size`        | `32px`                                                        | Component token, stays in Atlas Core | Sidebar navigation |
| `--navsidebar-icon-height`        | `40px`                                                        | Component token, stays in Atlas Core | Sidebar navigation |
| `--navsidebar-icon-width`         | `40px`                                                        | Component token, stays in Atlas Core | Sidebar navigation |
| `--navsidebar-animation-duration` | `250ms`                                                       | `--mx-shell-sidebar-duration`        |                    |
| `--navsidebar-animation-function` | `ease-in`                                                     | `--mx-shell-sidebar-easing`          |                    |

#### Topbar Navigation

| 4.x variable                | 4.x value                         | Atlas Core 5                         | Note               |
| --------------------------- | --------------------------------- | ------------------------------------ | ------------------ |
| `--navtopbar-font-size`     | `var(--font-size-default)`        | Component token, stays in Atlas Core | Top bar navigation |
| `--navtopbar-sub-font-size` | `var(--font-size-small)`          | Component token, stays in Atlas Core | Top bar navigation |
| `--navtopbar-glyph-size`    | `1.2em`                           | Component token, stays in Atlas Core | Top bar navigation |
| `--navtopbar-bg-secondary`  | `transparent`                     | Component token, stays in Atlas Core | Top bar navigation |
| `--navtopbar-border-radius` | `var(--navigation-border-radius)` | Component token, stays in Atlas Core | Top bar navigation |

#### Shadows

| 4.x variable            | 4.x value                     | Atlas Core 5        | Note                                                                                  |
| ----------------------- | ----------------------------- | ------------------- | ------------------------------------------------------------------------------------- |
| `--shadow-color-border` | `var(--border-color-default)` | Dropped             | The 4.x shadow helpers also draw a border. That border is Atlas look: Legacy keeps it |
| `--shadow-color`        | `var(--brand-default-300)`    | `--mx-shadow-color` |                                                                                       |
| `--shadow-small`        | `0 2px 4px 0`                 | `--mx-shadow-sm`    | 4.x holds offsets only, the new token is a complete `box-shadow` value                |
| `--shadow-medium`       | `0 4px 6px 0`                 | `--mx-shadow-md`    | 4.x holds offsets only, the new token is a complete `box-shadow` value                |
| `--shadow-large`        | `0 8px 10px 0`                | `--mx-shadow-lg`    | 4.x holds offsets only, the new token is a complete `box-shadow` value                |

#### Form Inputs

| 4.x variable                       | 4.x value                   | Atlas Core 5                         | Note                                                     |
| ---------------------------------- | --------------------------- | ------------------------------------ | -------------------------------------------------------- |
| `--form-label-color`               | `var(--font-color-default)` | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-label-size`                | `var(--font-size-default)`  | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-label-weight`              | `var(--font-weight-normal)` | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-label-gutter`              | `8px`                       | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-height`              | `auto`                      | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-padding-y`           | `8px`                       | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-padding-x`           | `8px`                       | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-static-padding-y`    | `8px`                       | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-static-padding-x`    | `0`                         | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-font-size`           | `var(--form-label-size)`    | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-line-height`         | `var(--line-height-base)`   | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-border-radius`       | `6px`                       | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-bg`                  | `var(--color-base)`         | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-bg-focus`            | `var(--color-base)`         | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-bg-hover`            | `var(--color-base)`         | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-bg-disabled`         | `var(--bg-color)`           | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-color`               | `var(--font-color-default)` | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-focus-color`         | `var(--form-input-color)`   | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content |
| `--form-input-disabled-color`      | `var(--gray-700)`           | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-placeholder-color`   | `#8a94a2`                   | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-border-color`        | `var(--brand-default)`      | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-border-focus-color`  | `var(--brand-primary)`      | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-border-hover-color`  | `#c5ccd5`                   | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-input-static-border-color` | `var(--gray-200)`           | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content |
| `--form-group-margin-bottom`       | `16px`                      | Component token, stays in Atlas Core | Built-in input widgets                                   |
| `--form-group-gutter`              | `16px`                      | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content |

#### Buttons

| 4.x variable                 | 4.x value                      | Atlas Core 5                         | Note                                                                  |
| ---------------------------- | ------------------------------ | ------------------------------------ | --------------------------------------------------------------------- |
| `--btn-font-size`            | `var(--font-size-default)`     | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-border-radius`        | `var(--border-radius-default)` | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-default-bg`           | `var(--color-base)`            | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-primary-bg`           | `var(--brand-primary)`         | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-success-bg`           | `var(--brand-success-600)`     | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-warning-bg`           | `var(--brand-warning-600)`     | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-danger-bg`            | `var(--brand-danger-600)`      | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-default-border-color` | `var(--brand-default)`         | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-primary-border-color` | `var(--brand-primary-600)`     | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-success-border-color` | `var(--brand-success-600)`     | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-warning-border-color` | `var(--brand-warning-600)`     | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-danger-border-color`  | `var(--brand-danger-600)`      | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-default-color`        | `var(--font-color-default)`    | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-primary-color`        | `var(--font-color-contrast)`   | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-success-color`        | `var(--font-color-contrast)`   | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-warning-color`        | `var(--font-color-contrast)`   | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-danger-color`         | `var(--font-color-contrast)`   | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-default-icon-color`   | `var(--gray-600)`              | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-default-bg-hover`     | `var(--brand-default-hover)`   | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-primary-bg-hover`     | `var(--brand-primary-hover)`   | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-success-bg-hover`     | `var(--brand-success-hover)`   | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-warning-bg-hover`     | `var(--brand-warning-hover)`   | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-danger-bg-hover`      | `var(--brand-danger-hover)`    | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-link-bg-hover`        | `var(--brand-default-hover)`   | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-default-bg-active`    | `var(--brand-default-300)`     | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-primary-bg-active`    | `var(--brand-primary-500)`     | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-success-bg-active`    | `var(--brand-success-500)`     | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-warning-bg-active`    | `var(--brand-warning-500)`     | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-danger-bg-active`     | `var(--brand-danger-500)`      | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-link-bg-active`       | `var(--brand-default-500)`     | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content              |

#### Header

| 4.x variable                 | 4.x value              | Atlas Core 5                                | Note                                                     |
| ---------------------------- | ---------------------- | ------------------------------------------- | -------------------------------------------------------- |
| `--header-min-height`        | `240px`                | Component token, moves to Atlas Web Content | Hero header building block (decision 12)                 |
| `--header-bg-color`          | `var(--brand-primary)` | Component token, moves to Atlas Web Content | Hero header building block (decision 12)                 |
| `--header-bgimage-filter`    | `brightness(60%)`      | Component token, moves to Atlas Web Content | Hero header building block (decision 12)                 |
| `--header-text-color`        | `var(--color-base)`    | Component token, moves to Atlas Web Content | Hero header building block (decision 12)                 |
| `--header-text-color-detail` | `rgba(0, 0, 0, 0.2)`   | Dropped                                     | Not read by Atlas Core, its layouts or Atlas Web Content |

#### Grid

| 4.x variable                       | 4.x value                     | Atlas Core 5                         | Note                        |
| ---------------------------------- | ----------------------------- | ------------------------------------ | --------------------------- |
| `--grid-border-color`              | `var(--border-color-default)` | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-bg`                        | `transparent`                 | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-bg-header`                 | `transparent`                 | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-bg-hover`                  | `#f6f7f9`                     | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-bg-selected`               | `var(--brand-primary-50)`     | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-bg-selected-hover`         | `var(--brand-primary-100)`    | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-bg-striped`                | `var(--brand-default-50)`     | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-footer-bg`                 | `var(--brand-default)`        | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-selected-color`            | `var(--font-color-default)`   | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-paging-bg`                 | `transparent`                 | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-paging-bg-hover`           | `transparent`                 | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-paging-border-color`       | `transparent`                 | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-paging-border-color-hover` | `transparent`                 | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-paging-color`              | `var(--gray-300)`             | Component token, stays in Atlas Core | Data grid and template grid |
| `--grid-paging-color-hover`        | `var(--brand-primary)`        | Component token, stays in Atlas Core | Data grid and template grid |

#### Tabs

| 4.x variable                | 4.x value                     | Atlas Core 5                         | Note          |
| --------------------------- | ----------------------------- | ------------------------------------ | ------------- |
| `--tabs-color`              | `var(--font-color-default)`   | Component token, stays in Atlas Core | Tab container |
| `--tabs-color-active`       | `var(--font-color-detail)`    | Component token, stays in Atlas Core | Tab container |
| `--tabs-lined-color-active` | `var(--font-color-detail)`    | Component token, stays in Atlas Core | Tab container |
| `--tabs-lined-border-width` | `3px`                         | Component token, stays in Atlas Core | Tab container |
| `--tabs-border-color`       | `var(--border-color-default)` | Component token, stays in Atlas Core | Tab container |
| `--tabs-lined-border-color` | `var(--brand-primary)`        | Component token, stays in Atlas Core | Tab container |
| `--tabs-bg`                 | `transparent`                 | Component token, stays in Atlas Core | Tab container |
| `--tabs-bg-pills`           | `var(--brand-default-200)`    | Component token, stays in Atlas Core | Tab container |
| `--tabs-bg-hover`           | `var(--brand-default-300)`    | Component token, stays in Atlas Core | Tab container |
| `--tabs-bg-active`          | `var(--brand-primary-600)`    | Component token, stays in Atlas Core | Tab container |

#### Modal

| 4.x variable                  | 4.x value                     | Atlas Core 5                         | Note                |
| ----------------------------- | ----------------------------- | ------------------------------------ | ------------------- |
| `--modal-header-bg`           | `transparent`                 | Component token, stays in Atlas Core | Pop-ups and dialogs |
| `--modal-header-border-color` | `var(--border-color-default)` | Component token, stays in Atlas Core | Pop-ups and dialogs |
| `--modal-header-color`        | `var(--font-color-header)`    | Component token, stays in Atlas Core | Pop-ups and dialogs |
| `--modal-body-bg`             | `var(--bg-color-secondary)`   | Component token, stays in Atlas Core | Pop-ups and dialogs |
| `--modal-footer-bg`           | `var(--bg-color-secondary)`   | Component token, stays in Atlas Core | Pop-ups and dialogs |

#### Data View

| 4.x variable                       | 4.x value                     | Atlas Core 5                         | Note      |
| ---------------------------------- | ----------------------------- | ------------------------------------ | --------- |
| `--dataview-controls-bg`           | `inherit`                     | Component token, stays in Atlas Core | Data view |
| `--dataview-controls-border-color` | `var(--border-color-default)` | Component token, stays in Atlas Core | Data view |
| `--dataview-controls-alignment`    | `left`                        | Component token, stays in Atlas Core | Data view |
| `--dataview-emptymessage-bg`       | `var(--bg-color)`             | Component token, stays in Atlas Core | Data view |
| `--dataview-emptymessage-color`    | `var(--font-color-default)`   | Component token, stays in Atlas Core | Data view |

#### Cards

| 4.x variable                | 4.x value                                                                   | Atlas Core 5                         | Note                       |
| --------------------------- | --------------------------------------------------------------------------- | ------------------------------------ | -------------------------- |
| `--card-shadow`             | `none`                                                                      | Component token, stays in Atlas Core | Card style design property |
| `--card-border`             | `var(--border-default)`                                                     | Component token, stays in Atlas Core | Card style design property |
| `--card-border-radius`      | `var(--border-radius-m)`                                                    | Component token, stays in Atlas Core | Card style design property |
| `--card-padding`            | `var(--spacing-medium)`                                                     | Component token, stays in Atlas Core | Card style design property |
| `--card-margin-bottom`      | `var(--spacing-smaller)`                                                    | Component token, stays in Atlas Core | Card style design property |
| `--card-bg`                 | `var(--bg-color-secondary)`                                                 | Component token, stays in Atlas Core | Card style design property |
| `--card-border-color-hover` | `color-mix(in srgb, var(--brand-primary) 45%, var(--border-color-default))` | Component token, stays in Atlas Core | Card style design property |
| `--card-shadow-hover`       | `0 6px 16px rgba(27, 35, 48, 0.1)`                                          | Component token, stays in Atlas Core | Card style design property |

#### Alerts

| 4.x variable                   | 4.x value                  | Atlas Core 5                                | Note                               |
| ------------------------------ | -------------------------- | ------------------------------------------- | ---------------------------------- |
| `--alert-primary-bg`           | `var(--brand-primary-50)`  | Component token, moves to Atlas Web Content | Alert building block (decision 12) |
| `--alert-success-bg`           | `var(--brand-success-50)`  | Component token, moves to Atlas Web Content | Alert building block (decision 12) |
| `--alert-warning-bg`           | `var(--brand-warning-50)`  | Component token, moves to Atlas Web Content | Alert building block (decision 12) |
| `--alert-danger-bg`            | `var(--brand-danger-50)`   | Component token, moves to Atlas Web Content | Alert building block (decision 12) |
| `--alert-primary-color`        | `var(--brand-primary-700)` | Component token, moves to Atlas Web Content | Alert building block (decision 12) |
| `--alert-success-color`        | `var(--brand-success-700)` | Component token, moves to Atlas Web Content | Alert building block (decision 12) |
| `--alert-warning-color`        | `var(--brand-warning-700)` | Component token, moves to Atlas Web Content | Alert building block (decision 12) |
| `--alert-danger-color`         | `var(--brand-danger-700)`  | Component token, moves to Atlas Web Content | Alert building block (decision 12) |
| `--alert-primary-border-color` | `var(--brand-primary-600)` | Component token, moves to Atlas Web Content | Alert building block (decision 12) |
| `--alert-success-border-color` | `var(--brand-success-600)` | Component token, moves to Atlas Web Content | Alert building block (decision 12) |
| `--alert-warning-border-color` | `var(--brand-warning-600)` | Component token, moves to Atlas Web Content | Alert building block (decision 12) |
| `--alert-danger-border-color`  | `var(--brand-danger-600)`  | Component token, moves to Atlas Web Content | Alert building block (decision 12) |

#### Wizard

| 4.x variable                     | 4.x value                     | Atlas Core 5                                | Note                                                     |
| -------------------------------- | ----------------------------- | ------------------------------------------- | -------------------------------------------------------- |
| `--wizard-step-height`           | `48px`                        | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |
| `--wizard-step-number-size`      | `64px`                        | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |
| `--wizard-step-number-font-size` | `var(--font-size-h3)`         | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |
| `--wizard-default-bg`            | `var(--color-base)`           | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |
| `--wizard-default-color`         | `var(--color-base)`           | Dropped                                     | Not read by Atlas Core, its layouts or Atlas Web Content |
| `--wizard-default-step-color`    | `var(--font-color-default)`   | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |
| `--wizard-default-border-color`  | `var(--border-color-default)` | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |
| `--wizard-active-bg`             | `var(--brand-primary-200)`    | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |
| `--wizard-active-color`          | `var(--brand-primary-700)`    | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |
| `--wizard-active-step-color`     | `var(--brand-primary-700)`    | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |
| `--wizard-active-border-color`   | `var(--brand-primary-700)`    | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |
| `--wizard-visited-bg`            | `var(--brand-success-200)`    | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |
| `--wizard-visited-color`         | `var(--brand-success-700)`    | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |
| `--wizard-visited-step-color`    | `var(--brand-success-700)`    | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |
| `--wizard-visited-border-color`  | `var(--brand-success-700)`    | Component token, moves to Atlas Web Content | Wizard building block (decision 12)                      |

#### Labels and badges

| 4.x variable                   | 4.x value                     | Atlas Core 5                         | Note                                                           |
| ------------------------------ | ----------------------------- | ------------------------------------ | -------------------------------------------------------------- |
| `--label-default-bg`           | `var(--border-color-default)` | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |
| `--label-primary-bg`           | `var(--brand-primary-100)`    | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |
| `--label-success-bg`           | `var(--brand-success-100)`    | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |
| `--label-warning-bg`           | `var(--brand-warning-100)`    | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |
| `--label-danger-bg`            | `var(--brand-danger-100)`     | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |
| `--label-default-border-color` | `var(--label-default-bg)`     | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content       |
| `--label-primary-border-color` | `var(--label-primary-bg)`     | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content       |
| `--label-success-border-color` | `var(--label-success-bg)`     | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content       |
| `--label-warning-border-color` | `var(--label-warning-bg)`     | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content       |
| `--label-danger-border-color`  | `var(--label-danger-bg)`      | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content       |
| `--label-default-color`        | `var(--font-color-detail)`    | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |
| `--label-primary-color`        | `var(--brand-primary-700)`    | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |
| `--label-success-color`        | `var(--brand-success-700)`    | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |
| `--label-warning-color`        | `var(--brand-warning-700)`    | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |
| `--label-danger-color`         | `var(--brand-danger-700)`     | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |

#### Groupbox

| 4.x variable               | 4.x value                    | Atlas Core 5                         | Note                                                                                            |
| -------------------------- | ---------------------------- | ------------------------------------ | ----------------------------------------------------------------------------------------------- |
| `--groupbox-default-bg`    | `var(--brand-default)`       | Component token, stays in Atlas Core | Group box Style design property                                                                 |
| `--groupbox-primary-bg`    | `var(--brand-primary-600)`   | Component token, stays in Atlas Core | Group box Style design property                                                                 |
| `--groupbox-success-bg`    | `var(--brand-success-600)`   | Component token, stays in Atlas Core | Group box Style design property                                                                 |
| `--groupbox-warning-bg`    | `var(--brand-warning-600)`   | Component token, stays in Atlas Core | Group box Style design property                                                                 |
| `--groupbox-danger-bg`     | `var(--brand-danger-600)`    | Component token, stays in Atlas Core | Group box Style design property                                                                 |
| `--groupbox-white-bg`      | `var(--color-base-600)`      | Component token, stays in Atlas Core | Group box Style design property. Bug in 4.x: Reads `--color-base-600`, which is never generated |
| `--groupbox-default-color` | `var(--font-color-default)`  | Component token, stays in Atlas Core | Group box Style design property                                                                 |
| `--groupbox-primary-color` | `var(--font-color-contrast)` | Component token, stays in Atlas Core | Group box Style design property                                                                 |
| `--groupbox-success-color` | `var(--font-color-contrast)` | Component token, stays in Atlas Core | Group box Style design property                                                                 |
| `--groupbox-warning-color` | `var(--font-color-contrast)` | Component token, stays in Atlas Core | Group box Style design property                                                                 |
| `--groupbox-danger-color`  | `var(--font-color-contrast)` | Component token, stays in Atlas Core | Group box Style design property                                                                 |
| `--groupbox-white-color`   | `var(--font-color-default)`  | Component token, stays in Atlas Core | Group box Style design property                                                                 |

#### Callouts

| 4.x variable              | 4.x value                   | Atlas Core 5                         | Note                                                     |
| ------------------------- | --------------------------- | ------------------------------------ | -------------------------------------------------------- |
| `--callout-primary-color` | `var(--brand-primary-600)`  | Component token, stays in Atlas Core | Group box Callout style design property                  |
| `--callout-default-color` | `var(--font-color-default)` | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content |
| `--callout-success-color` | `var(--brand-success-700)`  | Component token, stays in Atlas Core | Group box Callout style design property                  |
| `--callout-warning-color` | `var(--brand-warning-700)`  | Component token, stays in Atlas Core | Group box Callout style design property                  |
| `--callout-danger-color`  | `var(--brand-danger-600)`   | Component token, stays in Atlas Core | Group box Callout style design property                  |
| `--callout-primary-bg`    | `var(--brand-primary-100)`  | Component token, stays in Atlas Core | Group box Callout style design property                  |
| `--callout-default-bg`    | `var(--gray-50)`            | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content |
| `--callout-success-bg`    | `var(--brand-success-100)`  | Component token, stays in Atlas Core | Group box Callout style design property                  |
| `--callout-warning-bg`    | `var(--brand-warning-100)`  | Component token, stays in Atlas Core | Group box Callout style design property                  |
| `--callout-danger-bg`     | `var(--brand-danger-100)`   | Component token, stays in Atlas Core | Group box Callout style design property                  |

#### Timeline

| 4.x variable                        | 4.x value                      | Atlas Core 5                         | Note     |
| ----------------------------------- | ------------------------------ | ------------------------------------ | -------- |
| `--timeline-icon-color`             | `var(--brand-primary)`         | Component token, moves to the widget | Timeline |
| `--timeline-border-color`           | `var(--border-color-default)`  | Component token, moves to the widget | Timeline |
| `--timeline-event-time-color`       | `var(--brand-primary)`         | Component token, moves to the widget | Timeline |
| `--timeline-icon-size`              | `18px`                         | Component token, moves to the widget | Timeline |
| `--timeline-image-size`             | `36px`                         | Component token, moves to the widget | Timeline |
| `--timeline-grouping-size`          | `120px`                        | Component token, moves to the widget | Timeline |
| `--timeline-grouping-border-radius` | `30px`                         | Component token, moves to the widget | Timeline |
| `--timeline-grouping-border-color`  | `var(--timeline-border-color)` | Component token, moves to the widget | Timeline |

#### Accordion

| 4.x variable                            | 4.x value                     | Atlas Core 5                         | Note                                                                 |
| --------------------------------------- | ----------------------------- | ------------------------------------ | -------------------------------------------------------------------- |
| `--accordion-header-default-bg`         | `var(--bg-color-secondary)`   | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-default-bg-hover`   | `var(--brand-default-hover)`  | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-default-color`      | `var(--font-color-header)`    | Component token, moves to the widget | Accordion                                                            |
| `--accordion-default-border-color`      | `var(--border-color-default)` | Component token, moves to the widget | Accordion                                                            |
| `--accordion-bg-striped`                | `var(--brand-default-200)`    | Component token, moves to the widget | Accordion                                                            |
| `--accordion-bg-striped-hover`          | `var(--brand-default-hover)`  | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-primary-bg`         | `var(--brand-primary-600)`    | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-secondary-bg`       | `var(--bg-color-secondary)`   | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-success-bg`         | `var(--brand-success-600)`    | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-warning-bg`         | `var(--brand-warning-600)`    | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-danger-bg`          | `var(--brand-danger-600)`     | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-primary-bg-hover`   | `var(--brand-primary-hover)`  | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-secondary-bg-hover` | `var(---brand-default-hover)` | Component token, moves to the widget | Accordion. Bug in 4.x: Reads `---brand-default-hover` (three dashes) |
| `--accordion-header-success-bg-hover`   | `var(--brand-success-hover)`  | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-warning-bg-hover`   | `var(--brand-warning-hover)`  | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-danger-bg-hover`    | `var(--brand-danger-hover)`   | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-primary-color`      | `var(--font-color-contrast)`  | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-secondary-color`    | `var(--brand-primary)`        | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-success-color`      | `var(--font-color-contrast)`  | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-warning-color`      | `var(--font-color-contrast)`  | Component token, moves to the widget | Accordion                                                            |
| `--accordion-header-danger-color`       | `var(--font-color-contrast)`  | Component token, moves to the widget | Accordion                                                            |
| `--accordion-primary-border-color`      | `var(--brand-primary)`        | Component token, moves to the widget | Accordion                                                            |
| `--accordion-secondary-border-color`    | `var(--gray-200)`             | Component token, moves to the widget | Accordion                                                            |
| `--accordion-success-border-color`      | `var(--brand-success)`        | Component token, moves to the widget | Accordion                                                            |
| `--accordion-warning-border-color`      | `var(--brand-warning)`        | Component token, moves to the widget | Accordion                                                            |
| `--accordion-danger-border-color`       | `var(--brand-danger)`         | Component token, moves to the widget | Accordion                                                            |

#### Spacing

| 4.x variable                  | 4.x value                                                                                                               | Atlas Core 5                         | Note                                                                                                |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------------------------- |
| `--spacing-none`              | `0px`                                                                                                                   | `--mx-space-none`                    |                                                                                                     |
| `--spacing-smallest`          | `2px`                                                                                                                   | `--mx-space-2xs`                     |                                                                                                     |
| `--spacing-smaller`           | `4px`                                                                                                                   | `--mx-space-xs`                      |                                                                                                     |
| `--spacing-small`             | `8px`                                                                                                                   | `--mx-space-sm`                      |                                                                                                     |
| `--spacing-medium`            | `16px`                                                                                                                  | `--mx-space-md`                      |                                                                                                     |
| `--t-spacing-medium`          | `16px`                                                                                                                  | Dropped                              | Per-device copy of a spacing step. Core uses one scale; Legacy keeps the responsive spacing helpers |
| `--m-spacing-medium`          | `16px`                                                                                                                  | Dropped                              | Per-device copy of a spacing step. Core uses one scale; Legacy keeps the responsive spacing helpers |
| `--spacing-large`             | `24px`                                                                                                                  | `--mx-space-lg`                      |                                                                                                     |
| `--t-spacing-large`           | `24px`                                                                                                                  | Dropped                              | Per-device copy of a spacing step. Core uses one scale; Legacy keeps the responsive spacing helpers |
| `--m-spacing-large`           | `16px`                                                                                                                  | Dropped                              | Per-device copy of a spacing step. Core uses one scale; Legacy keeps the responsive spacing helpers |
| `--spacing-larger`            | `32px`                                                                                                                  | `--mx-space-xl`                      |                                                                                                     |
| `--spacing-largest`           | `48px`                                                                                                                  | `--mx-space-2xl`                     |                                                                                                     |
| `--layout-spacing-top`        | `24px`                                                                                                                  | Dropped                              | One side of the layout padding. Replaced by the shorthand token                                     |
| `--layout-spacing-right`      | `24px`                                                                                                                  | Dropped                              | One side of the layout padding. Replaced by the shorthand token                                     |
| `--layout-spacing-bottom`     | `24px`                                                                                                                  | Dropped                              | One side of the layout padding. Replaced by the shorthand token                                     |
| `--layout-spacing-left`       | `24px`                                                                                                                  | Dropped                              | One side of the layout padding. Replaced by the shorthand token                                     |
| `--t-layout-spacing-top`      | `24px`                                                                                                                  | Dropped                              | One side of the layout padding. Replaced by the shorthand token                                     |
| `--t-layout-spacing-right`    | `24px`                                                                                                                  | Dropped                              | One side of the layout padding. Replaced by the shorthand token                                     |
| `--t-layout-spacing-bottom`   | `24px`                                                                                                                  | Dropped                              | One side of the layout padding. Replaced by the shorthand token                                     |
| `--t-layout-spacing-left`     | `24px`                                                                                                                  | Dropped                              | One side of the layout padding. Replaced by the shorthand token                                     |
| `--m-layout-spacing-top`      | `16px`                                                                                                                  | Dropped                              | One side of the layout padding. Replaced by the shorthand token                                     |
| `--m-layout-spacing-right`    | `16px`                                                                                                                  | Dropped                              | One side of the layout padding. Replaced by the shorthand token                                     |
| `--m-layout-spacing-bottom`   | `16px`                                                                                                                  | Dropped                              | One side of the layout padding. Replaced by the shorthand token                                     |
| `--m-layout-spacing-left`     | `16px`                                                                                                                  | Dropped                              | One side of the layout padding. Replaced by the shorthand token                                     |
| `--layout-spacing`            | `var(--layout-spacing-top) var(--layout-spacing-right) var(--layout-spacing-bottom) var(--layout-spacing-left)`         | `--mx-layout-padding`                |                                                                                                     |
| `--m-layout-spacing`          | `var(--m-layout-spacing-top) var(--m-layout-spacing-right) var(--m-layout-spacing-bottom) var(--m-layout-spacing-left)` | `--mx-layout-padding-sm`             |                                                                                                     |
| `--t-layout-spacing`          | `var(--t-layout-spacing-top) var(--t-layout-spacing-right) var(--t-layout-spacing-bottom) var(--t-layout-spacing-left)` | `--mx-layout-padding-md`             |                                                                                                     |
| `--gutter-size`               | `var(--spacing-medium)`                                                                                                 | Component token, stays in Atlas Core | Hook that the Default item gap design property sets per container. Default reads `--mx-space-md`    |
| `--padding-table-cell-top`    | `8px`                                                                                                                   | Component token, stays in Atlas Core | Table                                                                                               |
| `--padding-table-cell-bottom` | `8px`                                                                                                                   | Component token, stays in Atlas Core | Table                                                                                               |
| `--padding-table-cell-left`   | `8px`                                                                                                                   | Component token, stays in Atlas Core | Table                                                                                               |
| `--padding-table-cell-right`  | `8px`                                                                                                                   | Component token, stays in Atlas Core | Table                                                                                               |

#### Button variants inverse and info

| 4.x variable                 | 4.x value                  | Atlas Core 5                         | Note                                                                  |
| ---------------------------- | -------------------------- | ------------------------------------ | --------------------------------------------------------------------- |
| `--btn-inverse-bg`           | `var(--brand-primary-400)` | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-info-bg`              | `var(--brand-primary-300)` | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-inverse-border-color` | `var(--brand-primary-400)` | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-info-border-color`    | `var(--brand-primary-300)` | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-inverse-color`        | `var(--color-base)`        | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-info-color`           | `var(--color-base)`        | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-inverse-bg-hover`     | `var(--brand-primary-300)` | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |
| `--btn-info-bg-hover`        | `var(--brand-primary-300)` | Component token, stays in Atlas Core | Buttons. Studio Pro's Button style property offers all seven variants |

#### Alerts

| 4.x variable                | 4.x value                  | Atlas Core 5                                | Note                               |
| --------------------------- | -------------------------- | ------------------------------------------- | ---------------------------------- |
| `--alert-info-bg`           | `var(--brand-primary-50)`  | Component token, moves to Atlas Web Content | Alert building block (decision 12) |
| `--alert-info-color`        | `var(--brand-primary-600)` | Component token, moves to Atlas Web Content | Alert building block (decision 12) |
| `--alert-info-border-color` | `var(--brand-primary)`     | Component token, moves to Atlas Web Content | Alert building block (decision 12) |

#### Labels

| 4.x variable                   | 4.x value                  | Atlas Core 5                         | Note                                                           |
| ------------------------------ | -------------------------- | ------------------------------------ | -------------------------------------------------------------- |
| `--label-info-bg`              | `var(--brand-primary-300)` | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |
| `--label-inverse-bg`           | `var(--brand-primary-600)` | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |
| `--label-info-border-color`    | `var(--brand-primary-300)` | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content       |
| `--label-inverse-border-color` | `var(--brand-primary-600)` | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content       |
| `--label-info-color`           | `var(--color-base)`        | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |
| `--label-inverse-color`        | `var(--color-base)`        | Component token, stays in Atlas Core | Label Style design property (decision 10). See open question 4 |

#### Groupbox

| 4.x variable               | 4.x value                  | Atlas Core 5                         | Note                            |
| -------------------------- | -------------------------- | ------------------------------------ | ------------------------------- |
| `--groupbox-inverse-bg`    | `var(--brand-primary-600)` | Component token, stays in Atlas Core | Group box Style design property |
| `--groupbox-info-bg`       | `var(--brand-primary-300)` | Component token, stays in Atlas Core | Group box Style design property |
| `--groupbox-inverse-color` | `var(--color-base)`        | Component token, stays in Atlas Core | Group box Style design property |
| `--groupbox-info-color`    | `var(--color-base)`        | Component token, stays in Atlas Core | Group box Style design property |

#### Callouts

| 4.x variable           | 4.x value                  | Atlas Core 5                         | Note                                    |
| ---------------------- | -------------------------- | ------------------------------------ | --------------------------------------- |
| `--callout-info-color` | `var(--brand-primary-300)` | Component token, stays in Atlas Core | Group box Callout style design property |
| `--callout-info-bg`    | `var(--brand-primary-50)`  | Component token, stays in Atlas Core | Group box Callout style design property |

#### Breakpoints

| 4.x variable   | 4.x value        | Atlas Core 5          | Note                                                        |
| -------------- | ---------------- | --------------------- | ----------------------------------------------------------- |
| `--screen-xs`  | `#{$screen-xs}`  | `--mx-breakpoint-xs`  | Read-only copy of `$screen-*`. Media queries cannot read it |
| `--screen-sm`  | `#{$screen-sm}`  | `--mx-breakpoint-sm`  | Read-only copy of `$screen-*`. Media queries cannot read it |
| `--screen-md`  | `#{$screen-md}`  | `--mx-breakpoint-md`  | Read-only copy of `$screen-*`. Media queries cannot read it |
| `--screen-lg`  | `#{$screen-lg}`  | `--mx-breakpoint-lg`  | Read-only copy of `$screen-*`. Media queries cannot read it |
| `--screen-xl`  | `#{$screen-xl}`  | `--mx-breakpoint-xl`  | Read-only copy of `$screen-*`. Media queries cannot read it |
| `--screen-xxl` | `#{$screen-xxl}` | `--mx-breakpoint-2xl` | Read-only copy of `$screen-*`. Media queries cannot read it |

#### Legacy variables

| 4.x variable     | 4.x value         | Atlas Core 5 | Note                                                                                                 |
| ---------------- | ----------------- | ------------ | ---------------------------------------------------------------------------------------------------- |
| `--gray-lighter` | `var(--gray-50)`  | Dropped      | Old alias of a neutral shade. Use `--mx-palette-neutral-*`. Read by web-widgets, see open question 6 |
| `--gray-light`   | `var(--gray-300)` | Dropped      | Old alias of a neutral shade. Use `--mx-palette-neutral-*`. Read by web-widgets, see open question 6 |
| `--gray-primary` | `var(--gray-200)` | Dropped      | Old alias of a neutral shade. Use `--mx-palette-neutral-*`. Read by web-widgets, see open question 6 |
| `--gray-dark`    | `var(--gray-700)` | Dropped      | Old alias of a neutral shade. Use `--mx-palette-neutral-*`. Read by web-widgets, see open question 6 |
| `--gray-darker`  | `var(--gray-800)` | Dropped      | Old alias of a neutral shade. Use `--mx-palette-neutral-*`. Read by web-widgets, see open question 6 |

#### Color variations

| 4.x variable              | 4.x value                  | Atlas Core 5 | Note                                                                                                     |
| ------------------------- | -------------------------- | ------------ | -------------------------------------------------------------------------------------------------------- |
| `--color-default-darker`  | `var(--gray-700)`          | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-default-dark`    | `var(--gray-600)`          | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-default-light`   | `var(--gray-100)`          | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-default-lighter` | `var(--gray-50)`           | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-primary-darker`  | `var(--brand-primary-700)` | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-primary-dark`    | `var(--brand-primary-600)` | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-primary-light`   | `var(--brand-primary-100)` | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-primary-lighter` | `var(--brand-primary-50)`  | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-success-darker`  | `var(--brand-success-700)` | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-success-dark`    | `var(--brand-success-600)` | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-success-light`   | `var(--brand-success-100)` | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-success-lighter` | `var(--brand-success-50)`  | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-warning-darker`  | `var(--brand-warning-700)` | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-warning-dark`    | `var(--brand-warning-600)` | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-warning-light`   | `var(--brand-warning-100)` | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-warning-lighter` | `var(--brand-warning-50)`  | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-danger-darker`   | `var(--brand-danger-700)`  | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-danger-dark`     | `var(--brand-danger-600)`  | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-danger-light`    | `var(--brand-danger-100)`  | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |
| `--color-danger-lighter`  | `var(--brand-danger-50)`   | Dropped      | Old alias of a shade. Use the `--mx-palette-*-{50..900}` scale. Read by web-widgets, see open question 6 |

#### Grid and list view padding

| 4.x variable                | 4.x value | Atlas Core 5                         | Note                                                     |
| --------------------------- | --------- | ------------------------------------ | -------------------------------------------------------- |
| `--grid-padding-top`        | `16px`    | Component token, stays in Atlas Core | Data grid and template grid                              |
| `--grid-padding-right`      | `16px`    | Component token, stays in Atlas Core | Data grid and template grid                              |
| `--grid-padding-bottom`     | `16px`    | Component token, stays in Atlas Core | Data grid and template grid                              |
| `--grid-padding-left`       | `16px`    | Component token, stays in Atlas Core | Data grid and template grid                              |
| `--listview-padding-top`    | `16px`    | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content |
| `--listview-padding-right`  | `16px`    | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content |
| `--listview-padding-bottom` | `16px`    | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content |
| `--listview-padding-left`   | `16px`    | Dropped                              | Not read by Atlas Core, its layouts or Atlas Web Content |
