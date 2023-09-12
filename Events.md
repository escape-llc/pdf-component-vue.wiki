Document the various `emit` events.

## Progress (`@progress`)
Emitted while `pdfjs` loads document bytes.

## Password Requested (`@password-requested`)
Emitted when `pdfjs` requires a password to open the document.

## Loaded (`@loaded`)
Emitted when `pdfjs` has completed loading the document, and before rendering pages.

### Data
The data is the `PDFDocumentProxy` returned from `pdfjs`.

## Loading Failed (`@loading-failed`)
Emitted when there is an error during the loading process.

### Data
The data is the `Error` that occurred.

## Rendered (`@rendered`)
Emitted when all pages are rendered.

### Data
The data is the list of pages rendered.

## Rendering Failed (`@rendering-failed`)
Emitted when there is an error during the rendering process.

### Data
The data is the `Error` that occurred.

## Printed (`@printed`)
Emitted after printing has completed.

### Data
The data is the (hidden) `iframe` generated.

## Printing Failed (`@printing-failed`)
Emitted when there is an error during the printing process.

### Data
The data is the `Error` that occurred.

## Page Click (`@page-click`)
Emitted when clicking on a page container `div`.

### Data
The data is the page information clicked.

## Internal Link Clicked (`@internal-link-clicked`)
Emitted from `pdfjs` when clicking on an "internal" PDF link, i.e. a link that is not "external".

### Data
The data is the page number clicked.