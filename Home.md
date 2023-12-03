Welcome to the pdf-component-vue wiki!

[![npm version](https://badge.fury.io/js/pdf-component-vue.svg)](https://badge.fury.io/js/pdf-component-vue)
[![npm dl](https://img.shields.io/npm/dm/pdf-component-vue)](https://npmjs.com/package/pdf-component-vue)
![workflow](https://github.com/escape-llc/pdf-component-vue/actions/workflows/node.js.yml//badge.svg)
![e2e](https://github.com/escape-llc/pdf-component-vue/actions/workflows/playwright.yml//badge.svg)
![codeql](https://github.com/escape-llc/pdf-component-vue/actions/workflows/github-code-scanning/codeql/badge.svg)
[![license](https://img.shields.io/npm/l/pdf-component-vue)](https://github.com/escape-llc/pdf-component-vue/blob/main/LICENSE)

~~~~~~
npm install pdf-component-vue
~~~~~~

This is an up-to-date `pdfjs`-based Vue JS component, primarily for rendering tiles (i.e. PDF pages) in a `grid` or `flex` layout. It is not a (full-blown) viewer, but could be used to make one.

## Demo Pages
The demo app that is part of the repo presents some common use cases.  Below are sample screen captures.

### Faux Viewer Demo
![image](https://github.com/escape-llc/pdf-component-vue/assets/3513926/528e064b-de59-42a3-a872-6b68d4edf744)

### Tile Navigation Demo
![image](https://github.com/escape-llc/pdf-component-vue/assets/3513926/281a397a-0cb9-4123-95c1-5d62e5268030)

### Page Management Demo
![image](https://github.com/escape-llc/pdf-component-vue/assets/3513926/1eabe935-182b-4288-9e82-de53274dd1a2)


## `pdfjs`

Many existing components are built on a very old version of `pdfjs` like `2.x`.  We aim to stay current with the `pdfjs` package.

Package `0.2.0` targets `3.11.174`.  This should match the badge displayed below.

[![npm version](https://badge.fury.io/js/pdfjs-dist.svg)](https://badge.fury.io/js/pdfjs-dist)

### Unbound `pdfjs`

Depending on factors, we may release a package that has `pdfjs` as a `peerDependency` to further reduce package size, and allow you to control what version of `pdfjs` to use and how to deploy it in your application.  Bundling `pdfjs` inside our package accounts for about 3MB, quite a lot!

## Goals

* CSS-agnostic, but biased towards `grid` and `flex` treatment.
  * You control the styles used for all major layout elements.
* Lots of `$emit` for flexibility on the consumer.
* Leverage `slot` for content injection.
* Page management baked-in.
  * Only render pages that are visible to user.
* Real-time scrolling via `IntersectionObserver`.
* Page tile sizing based on containing element.
* Resizing baked in via `ResizeObserver`.
* Be `ref`-free; all interactions are via props and `emit` events.

## Not Goals

* Be a PDF viewer.
* Support down-level browsers.
  * `pdfjs` has a `legacy` package *we are not using it!*
* Support legacy module formats, e.g. `umd`.
  * The same browsers that don't need legacy support also support native ES modules.
  * Package is smaller.
* Typescript support.
  * Accepting PR from anyone who wants to add it.
