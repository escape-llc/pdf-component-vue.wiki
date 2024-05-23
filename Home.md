Welcome to the pdf-component-vue wiki!

[![npm version](https://badge.fury.io/js/pdf-component-vue.svg)](https://badge.fury.io/js/pdf-component-vue)
[![npm dl](https://img.shields.io/npm/dm/pdf-component-vue)](https://npmjs.com/package/pdf-component-vue)
![workflow](https://github.com/escape-llc/pdf-component-vue/actions/workflows/node.js.yml//badge.svg)
![e2e](https://github.com/escape-llc/pdf-component-vue/actions/workflows/playwright.yml//badge.svg)
![codeql](https://github.com/escape-llc/pdf-component-vue/actions/workflows/github-code-scanning/codeql/badge.svg)
[![codecov](https://codecov.io/gh/escape-llc/pdf-component-vue/graph/badge.svg?token=G1D6GRWM0K)](https://codecov.io/gh/escape-llc/pdf-component-vue)
[![license](https://img.shields.io/npm/l/pdf-component-vue)](https://github.com/escape-llc/pdf-component-vue/blob/main/LICENSE)

~~~~~~
npm install pdf-component-vue
~~~~~~

This is an up-to-date `pdfjs`-based Vue JS component, primarily for rendering tiles (i.e. PDF pages) in a `grid` or `flex` layout. It is not a (full-blown) viewer, but could be used to make one.

## Important Notice About Hosting `pdfjs`
Starting in package `0.7.0` we are no longer bundling the `pdfjs` packages into our package; this is now your responsibility!

Some benefits:
* our package is now very tiny.
* we now operate with version `4.x`, which had `import` issues due to top-level `await`.  Importing these modules from your application's scope provides an appropriate top-level context to `await` in.
* we will still operate with version `3.x` for those still clinging to SVG rendering, which is removed from `4.x`.
* you may now reference your `pdfjs` bundles from:
  * your application bundle
  * a CDN
  * copy of `mjs` modules (e.g. via the `public` folder)

## Demo Pages
The demo app that is part of the repo presents some common use cases.  Below are sample screen captures.

### Faux Viewer Demo

![image](https://github.com/escape-llc/pdf-component-vue/assets/3513926/c9f87951-6921-411d-bac6-3a6fe3b69ffc)

Demonstrates:

* loading a local PDF of your choice into two instances of the component: one for the sidebar, and one for the main page view.
* `WIDTH` mode on the sidebar, `HEIGHT` mode on the main page view.
* the Command Port.
  * document outline (custom command)
  * document navigation (ootb)
  * print document (ootb)
* unwrapping the PDF outline if available, and binding it to a third-party treeview UI.
* Scroll Management (sidebar).
* manage the "selected page" and "go to" a page.
  * by clicking the sidebar.
  * by clicking the outline.

### Tile Navigation Demo

![image](https://github.com/escape-llc/pdf-component-vue/assets/3513926/96d5866b-a3c5-4a23-b77a-6dd48169e841)

Demonstrates:

* `HEIGHT` mode.
* Page Management.
* Tile Configuration for a 2-by-3 tile grid.
* "Scrolling" the start tile.

### Page Management Demo

![image](https://github.com/escape-llc/pdf-component-vue/assets/3513926/e31c9cb8-52f6-490d-a622-30112bd7be7a)

Demonstrates:

* `HEIGHT` mode.
* Tile Configuration for a 4-by-4 tile grid.
* Page Management zones `HOT` and `WARM`.
* manage the "selected page" and update Page Management.

## `pdfjs`

Many existing components are built on a very old version of `pdfjs` like `2.x`.  We aim to stay current with the `pdfjs` package.

Packages up to `0.6.0` target `3.11.174`.

> Starting with package `0.7.0` we no longer target or bundle a specific version of `pdfjs`.  You may use `3.11.174` or any `4.x` version.

[![npm version](https://badge.fury.io/js/pdfjs-dist.svg)](https://badge.fury.io/js/pdfjs-dist)

### Unbound `pdfjs`

Depending on factors, we may release a package that has `pdfjs` as a `peerDependency` to further reduce package size, and allow you to control what version of `pdfjs` to use and how to deploy it in your application.  Bundling `pdfjs` inside our package accounts for about 3MB, quite a lot!

> Starting with package `0.7.0` this is the only package available.

## Goals

* Bring-your-own-grid CSS layout.
  * You control the styles used for all major layout elements.
* Lots of `$emit` for flexibility on the consumer.
* Leverage `slot` for content injection.
* Opt-in feature model.
  * Activate only the features you need via props.
* Page (container) sizing based on containing element.
* OOTB Page Management.
  * Render only the pages visible to the user.
* OOTB Real-time scrolling via `IntersectionObserver`.
* OOTB Resizing via `ResizeObserver`.
* Be `ref`-free; all interactions are via props and `emit` events.
* Be on the latest builds of dependencies and toolchain.
  * `vite` for build and packaging.
  * `vitest` for unit tests and coverage.
  * `playwright` for end-to-end tests.
* High level of unit test coverage.
  * We provide significantly higher coverage and number of tests compared to other authors.
  * We test more than whether the component simply mounts or not.
* End-to-end tests across multiple browsers.
  * We provide high confidence your application works in popular browsers.

## Not Goals

* Be a PDF viewer.
* Support down-level browsers.
  * `pdfjs` has a `legacy` package *we are not using it!*
* Support legacy module formats, e.g. `umd`.
  * The same browsers that don't need legacy support also support native ES modules.
  * Package is smaller.
* Support legacy build processes, e.g. other than `vite`.
* Support Typescript.
  * Accepting PR from anyone who wants to add it.
