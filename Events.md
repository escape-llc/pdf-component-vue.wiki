Document the various `emit` events.

## Page Info
Most of the events that refer to page information have the same structure:

* `id` - the page's DOM `id` attribute.
* `index` - the 0-relative page index in the list.
* `state` - the rendering state: `HOT`, `WARM`, `COLD`.
* `pageNumber` - the 1-relative page number.
* `gridRow` - the CSS `grid-row` value; may be `undefined`.
* `gridColumn` - the CSS `grid-column` value; may be `undefined`.
* `originalEvent` - the DOM `Event` that caused this event; `undefined` if not caused by a DOM event.

## Progress (`@progress`)
Emitted while `pdfjs` loads document bytes.

## Password Requested (`@password-requested`)
Emitted when `pdfjs` requires a password to open the document.

## Loaded (`@loaded`)
Emitted when `pdfjs` has completed loading the document, and before rendering pages.

### Data
The data is the `PDFDocumentProxy` returned from `pdfjs`.

## Load Failed (`@load-failed`)
Emitted when there is an error during the loading process.

### Data
The data is the `Error` that occurred.

## Rendered (`@rendered`)
Emitted when all pages are rendered.

### Data
The data is the list of pages rendered.

## Render Failed (`@render-failed`)
Emitted when there is an error during the rendering process.

### Data
The data is the `Error` that occurred.

## Printed (`@printed`)
Emitted after printing has completed.

### Data
The data is the (hidden) `iframe` generated.

## Print Failed (`@print-failed`)
Emitted when there is an error during the printing process.

### Data
The data is the `Error` that occurred.

## Page Click (`@page-click`)
Emitted when clicking on a page container `div`.

### Data
The data is the page information clicked.

## Internal Link Click (`@internal-link-click`)
Emitted from `pdfjs` when clicking on an "internal" PDF link, i.e. a link that is not "external".

### Data
The data is the page number clicked.

## Visible Pages (`@visible-pages`)
Emitted when `scrollManagement` is engaged.

### Data
The data is an `Array` of page information for visible pages tracked by the `IntersectionObserver`.

## Resize Pages (`@resize-pages`)
Emitted when `resizeManagement` is engaged.

### Data
The data is an `Array` of page information for resized pages tracked by the `ResizeObserver`.

* `page` the page information.
* `di` delta inline direction size change.
* `db` delta block direction size change.
* `upsize` whether element is increasing in size from previous.
* `redrawCanvas` settable by receiver; set to `true` to redraw the `canvas` layer.