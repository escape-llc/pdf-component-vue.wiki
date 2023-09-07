Welcome to the pdf-component-vue wiki!

[![npm version](https://badge.fury.io/js/pdf-component-vue.svg)](https://badge.fury.io/js/pdf-component-vue)

~~~~~~
npm install pdf-component-vue
~~~~~~

We are creating an up-to-date PDFJS-based Vue JS component.  This component is primarily for rendering tiles (i.e. PDF pages) in a `grid` or `flex` layout. 
 It is not a (full-blown) viewer, but could be used to make one.

## PDFJS

Many existing components are built on a very old version of `pdfjs` like `2.x`.  We aim to stay current with the `pdfjs` package

Currently targeting `3.10.111`.  This should match the badge displayed below.

[![npm version](https://badge.fury.io/js/pdfjs-dist.svg)](https://badge.fury.io/js/pdfjs-dist)

## Goals

* CSS-agnostic, but biased towards `grid` and `flex` treatment.
  * Allow you to control the styles used for all major layout elements.
* Lots of `$emit` for flexibility on the consumer.
* Leverage `slot` for content injection.
* "Smart" page management OOTB.
  * Only render pages that are visible to user.
* Real-time scrolling via `IntersectionObserver`.
* "Smart" page sizing based on containing element.
* "Smart" resizing via `ResizeObserver`.

## Not Goals

* Be a PDF viewer.
