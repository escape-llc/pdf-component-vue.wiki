Document the various `emit` events.

## Page Info
Most of the events that refer to page information have the same structure:

* `id` - the page's DOM `id` attribute.
* `index` - the 0-relative page index in the list.
* `state` - the rendering state: `HOT`, `WARM`, `COLD`.
* `pageNumber` - the 1-relative page number.
* `gridRow` - the CSS `grid-row` value; may be `undefined`.
* `gridColumn` - the CSS `grid-column` value; may be `undefined`.
* `scale` - the rendered scale factor.
* `originalEvent` - the DOM `Event` that caused this event; `undefined` if not caused by a DOM event.

> This object is **not reactive**.  The properties are not `ref`s.

## Table of Events

| Name | Emit | Data | Description |
|------|------|------|-------------|
| Progress           | `@progress`           |   | Emitted while `pdfjs` loads document bytes. |
| Password Requested | `@password-requested` |   | Emitted when `pdfjs` requires a password to open the document. |
| Loaded             | `@loaded`             | `PDFDocumentProxy` returned from `pdfjs`. | Emitted when `pdfjs` has completed loading the document, and before rendering pages. |
| Load Failed  | `@load-failed` | `Error` that occurred. | Emitted when there is an error during the loading process. |
| Rendered     | `@rendered` | `Array` of page info rendered. | Emitted when all pages are rendered. |
| Render Failed | `@render-failed` | `Error` that occurred. | Emitted when there is an error during the rendering process. |
| Printed       | `@printed` | The data is the (hidden) `iframe` generated. | Emitted after printing has completed. Removed in `0.4.0` and replaced with `@command-complete` emit. |
| Print Failed  | `@print-failed` | `Error` that occurred. | Emitted when there is an error during the printing process. Removed in `0.4.0` and replaced with `@command-complete` emit. |
| Command Complete | `@command-complete` | See below. | Emitted when a `Command` submitted to the `commandPort` has completed.  Added in `0.4.0`. |
| Page Click       | `@page-click` | Page Info clicked. | Emitted when clicking on a page container `div`. |
| Internal Link Click | `@internal-link-click` | Page number clicked. | Emitted from `pdfjs` when clicking on an "internal" PDF link, i.e. a link that is not "external". |
| Visible Pages | `@visible-pages` | `Array` of page info for visible pages tracked by the `IntersectionObserver`. | Emitted when `scrollConfiguration` is engaged. |
| Resize Pages | `@resize-pages` | `Array` of page info for resized pages tracked by the `ResizeObserver`.  See below | Emitted when `resizeConfiguration` is engaged. |
| Resize Complete | `@resize-complete` | `Array` of page info similar to that sent with `@resize-pages`, but with the updated `scale`. See below. | After all the resize logic has completed, this event is emitted. |

### Command Complete
* `ok` boolean - `true` on success `false` on error.
* `command` Command - the `Command` instance completed.
* `result` any|Error - the return value from `Command.execute` (if any) or the `Error` if there was an exception.

### Resize Pages
* `page` the page information.
* `di` delta inline direction size change.
* `db` delta block direction size change.
* `upsize` whether element is increasing in size from previous.
* `redrawCanvas` settable by receiver; set to `true` to redraw the `canvas` layer.

### Resize Complete
The data is an `Array` of page info similar to that sent with `@resize-pages`, but with the updated `scale`.