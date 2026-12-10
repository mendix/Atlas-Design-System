# Atlas 5 in Atlas-Design-System

Epic WC-3701: Atlas Core 5 becomes a thin neutral fallback, and the Atlas 4 look moves to a new Atlas Legacy module.
The decisions are in [atlas-plan-legacy.md](atlas-plan-legacy.md) (added by the first story branch).

This folder and the stacked branches below move the epic from `mendix/atlas` into this repository, so that it can be
reviewed here as one stack.

## Why here

This app stores its Mendix model as MPR v2: one file per model unit in `mprcontents/`. A model change shows up as a
readable diff, unit by unit. In `mendix/atlas` the model is not in the repository at all: the e2e test downloads this
app and patches it at run time.

The epic changes the model, not only the styles:

-   A new module, `Atlas_Legacy`, with its theme folder `themesource/atlas_legacy/web`.
-   Its compile order against Atlas Core (it must compile first, see "Module order" below).
-   Layouts, design properties and building blocks that later stories change can be checked against the pages of
    this app.

Reviewers see styles and model in one diff, in the app that runs them.

## Source of truth

| Period          | Where the work happens                                                                  |
| --------------- | --------------------------------------------------------------------------------------- |
| Now until 5.0.0 | This repository. New Atlas 5 work and review fixes go to the branches below             |
| 5.0.0 release   | One copy of `themesource/{atlas_core,atlas_web_content,atlas_legacy}` to `mendix/atlas` |
| After 5.0.0     | `mendix/atlas` again, as today                                                          |

In `mendix/atlas`, the pull requests whose content is fully here are closed, with their branches kept: #378, #381,
#382, #383, #384. Two stay open because they hold the tooling below: #379 (Atlas Legacy build package and Sass
validation) and #380 (e2e legacy mode). #379 still carries its copy of `atlas_legacy`, because that tooling reads it;
the copy here is the source.

## Layout of this folder

| Path                           | What                                                                                                                                                                                                                             |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `docs/atlas-5/README.md`       | This file                                                                                                                                                                                                                        |
| `docs/atlas-5/atlas-plan-*.md` | The plans of the epic: `-legacy` (WC-3573), `-tokens` (WC-3704), `-classification` (WC-3705). The earlier plan of 13-10-2026 (`atlas-plans.md`, phases 1 to 7) is replaced by them and stays in `mendix/atlas` on `atlas/themis` |
| `themesource/atlas_core`       | Same path as in Studio Pro. `mendix/atlas` keeps it in `packages/atlas/src/themesource`                                                                                                                                          |
| `themesource/atlas_legacy`     | New, from WC-3702                                                                                                                                                                                                                |

## Baseline

The epic branch `epic/WC-3701_atlas-5` starts from `main` (Atlas Core 4.6.0) and adds one baseline commit: the web
styles of `atlas_core`, `atlas_web_content` and `atlas_nativemobile_content` as on `atlas/themis` (Atlas Core 4.7 work in
progress, `d3c1b50`), and the plan files as they were before the epic (WC-3573 deletes the ones the epic replaces). Every story diff is then against `atlas/themis`,
the same base the `mendix/atlas` PRs use.

Native styles are not part of the baseline. This app keeps the compiled `.js` files, `mendix/atlas` keeps the `.ts`
sources, and no native file changed on `atlas/themis`.

## Stories

Each branch is cut from the one above it. Each PR shows only its own story.

| Jira    | Story                                        | Branch here                                 | Base                                      | `mendix/atlas` PR                                       |
| ------- | -------------------------------------------- | ------------------------------------------- | ----------------------------------------- | ------------------------------------------------------- |
| WC-3573 | Plan: Atlas Legacy decisions                 | `docs/WC-3573_atlas-legacy-decisions`       | `epic/WC-3701_atlas-5`                    | [#378](https://github.com/mendix/atlas/pull/378) closed |
| WC-3702 | Atlas Legacy skeleton and copy, model module | `feat/WC-3702_atlas-legacy-skeleton`        | `docs/WC-3573_atlas-legacy-decisions`     | [#379](https://github.com/mendix/atlas/pull/379) open   |
| WC-3703 | e2e legacy mode                              | none: tooling only, stays in `mendix/atlas` | -                                         | [#380](https://github.com/mendix/atlas/pull/380) open   |
| WC-3704 | Plan: semantic tokens                        | `docs/WC-3704_semantic-tokens`              | `feat/WC-3702_atlas-legacy-skeleton`      | [#381](https://github.com/mendix/atlas/pull/381) closed |
| WC-3705 | Plan: classify design properties             | `docs/WC-3705_classify-design-properties`   | `docs/WC-3704_semantic-tokens`            | [#382](https://github.com/mendix/atlas/pull/382) closed |
| WC-3706 | Atlas Core neutral layouts                   | `feat/WC-3706_atlas-core-neutral-layouts`   | `docs/WC-3705_classify-design-properties` | [#383](https://github.com/mendix/atlas/pull/383) closed |
| WC-3707 | Atlas Web Content on tokens                  | `feat/WC-3707_atlas-web-content-tokens`     | `feat/WC-3706_atlas-core-neutral-layouts` | [#384](https://github.com/mendix/atlas/pull/384) closed |

How the commits were moved:

-   `git format-patch` in `mendix/atlas`, `git am` here, authors and messages kept.
-   `packages/atlas/src/themesource/` became `themesource/`. Root `atlas-plan*.md` became `docs/atlas-5/atlas-plan*.md`.
-   Only each story's own commits. In `mendix/atlas`, #383 and #384 also contain the #379 and #380 commits.
-   WC-3705 was written on the first #381 head (`8844597`). Here it sits on the reviewed one (`b9fc210`).
-   Tooling files were left out (next section), so CHANGELOG and package README entries are only in the `mendix/atlas` PRs.
    WC-3706's last commit (`250aa1a`) only had such entries and is not here.
-   WC-3702 has two commits that exist only here: the `Atlas_Legacy` module in the model, and `$exclude-bootstrap` and
    `$exclude-mxui` set to `true` in `theme/web/exclusion-variables.scss`. From then on this app runs as an Atlas 5 app
    that keeps the Atlas 4 look: Atlas Core with its legacy parts excluded, plus Atlas Legacy.

## What stays in mendix/atlas

| Path                                             | What                                                                  |
| ------------------------------------------------ | --------------------------------------------------------------------- |
| `packages/atlas-legacy`                          | Build package of Atlas Legacy (package.json, build script, CHANGELOG) |
| `packages/atlas-core`, `atlas-web-content`       | CHANGELOG and README entries of the stories (see below)               |
| `.github/workflows/Build.yml`                    | Sass validation matrix, includes Atlas Legacy                         |
| `.github/workflows/AtlasE2ENightly.yml`          | Nightly e2e, with the `playwright-legacy` job                         |
| `packages/atlas/scripts/build.js`                | Sass validation of Atlas Legacy                                       |
| `packages/atlas/scripts/e2e.playwright.js`       | e2e full and legacy mode                                              |
| `packages/atlas/scripts/legacy/Atlas_Legacy.mpk` | Empty model-only module the e2e legacy mode imports                   |

The CHANGELOG and README entries of WC-3706 and WC-3707 (`packages/atlas-core`, `atlas-legacy`, `atlas-web-content`) are
on the `mendix/atlas` branches `feat/WC-3706_atlas-core-neutral-layouts` and `feat/WC-3707_atlas-web-content-tokens`.
Their PRs are closed, the branches are kept. The 5.0.0 copy to `mendix/atlas` takes them from there.

The `mendix/atlas` e2e suite downloads `main` of this repository. Its legacy mode imports `Atlas_Legacy.mpk`, which fails
once the app has the module (`mx module-import` refuses a module name that exists), and its full mode would run with the
exclusions above. So this stack does not go to `main` before the `mendix/atlas` e2e script is changed: drop the import
step and the exclusion patch in legacy mode, and set the exclusions back to `false` in full mode. That change belongs
to the 5.0.0 release work.

## Module order

Atlas Legacy must compile before Atlas Core in 4.x. Studio Pro generates `deployment/sass/main.scss` in this order:
non-UI Marketplace modules (alphabetical), UI resources modules (alphabetical, or the project's theme module order),
other modules, the theme. A plain new module lands after Atlas Core, so Legacy's Bootstrap would override Atlas.

On the WC-3702 branch the `Atlas_Legacy` module is marked as a Marketplace module (`FromAppStore`) and is not a UI
resources module. It was created with `mxcli` (`CREATE MODULE`, which keeps MPR v2; `mx module-import` saves the app as
MPR v1), then `FromAppStore` was set in the module unit. That puts it in the first group, before Atlas Core. Same trick
as the e2e package. It is a stopgap: the 5.0.0 release has to decide the UI resources flag and the order
(`atlas-plan-legacy.md`, open question 3). From WC-3706 on, Legacy's layout selectors win by specificity, so order
matters less for those areas.

## Open question: build and publish from here

Can this repository be the build and publish source of the Atlas modules, not only the review place?

What exists:

-   `mendix/atlas` already builds the MPK from this app. `scripts/release/module-automation/commons.js` clones this
    repository (`testProject` in `packages/atlas-core/package.json`), copies the Atlas styles in, and runs
    `mx create-module-package <mpr> Atlas_Core` in an mxbuild docker image.
-   So building the MPK straight from here works, with the same command.

What `mendix/atlas` adds on top:

| Step                    | Where today                                    |
| ----------------------- | ---------------------------------------------- |
| Version bump, CHANGELOG | `packages/*/package.json`, `CHANGELOG.md`      |
| GitHub release          | `CreateGitHubRelease.yml`                      |
| Marketplace upload      | `PublishMarketplace.yml`, marketplaceId 117187 |
| Sass validation in CI   | `Build.yml`                                    |
| e2e suite               | `AtlasE2ENightly.yml`, `packages/atlas/e2e`    |

Moving publishing here means porting those workflows. Not needed for this draft. To decide before 5.0.0.
