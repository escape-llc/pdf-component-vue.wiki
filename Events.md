Document the various `emit` events.

## Page Info
The events that refer to "Page Info" have the same structure:
| Name | Type | Description |
|------|------|-------------|
| id | String | the page's DOM `id` attribute. |
| index | Number | the 0-relative page index in the list. |
| state | Number |  the rendering state: `HOT`, `WARM`, `COLD`. |
| error | `Error`\|`undefined` |  rendering error, if any; otherwise `undefined`.<br>Added in `0.6.0`. |
| pageNumber | Number | the 1-relative page number. |
| gridRow | Number\|`undefined` | the CSS `grid-row` value or `undefined`. |
| gridColumn | Number\|`undefined` | the CSS `grid-column` value or `undefined`. |
| scale | Number | the rendered scale factor. |
| aspectRatio | Number | the page aspect ratio.<br>Added in `0.5.0`. |
| originalEvent | `Event`\|`undefined` | the initiating DOM `Event` or `undefined` if not caused by a DOM event.<br>Removed in `0.7.0` |

> Page Info is **not reactive**.  The properties are not `ref`s.

## Table of Events

| Name | Emit | Data | Emitted When |
|------|------|------|-------------|
| Progress           | `@progress`           |   | `pdfjs` loads document bytes. |
| Password Requested | `@password-requested` |   | `pdfjs` requires a password to open the document. |
| Loaded             | `@loaded`             | `PDFDocumentProxy` returned from `pdfjs`. | `pdfjs` has completed loading the document, and before rendering pages. |
| Load Failed  | `@load-failed` | `Error` that occurred. | An error during the loading process. |
| Rendered     | `@rendered` | `Array` of page info rendered. | All pages are rendered. |
| Render Failed | `@render-failed` | `Error` that occurred. | An error during the rendering process. |
| Printed       | `@printed` | The (hidden) `iframe` generated. | After printing has completed.<br>Removed in `0.4.0` and replaced with `PrintDocument` and  `@command-complete` emit. |
| Print Failed  | `@print-failed` | `Error` that occurred. | An error during the printing process.<br>Removed in `0.4.0` and replaced with `PrintDocument` and  `@command-complete` emit. |
| Command Complete | `@command-complete` | See below. | A `Command` submitted to the `commandPort` has completed.<br>Added in `0.4.0`. |
| Page Click       | `@page-click` | Page Info and click `Event`.<br>Changed in `0.7.0` | Clicking on a page container `div`. |
| Internal Link Click | `@internal-link-click` | Page number clicked. | `pdfjs` when clicking on an "internal" PDF link, i.e. a link that is not "external". |
| Visible Pages | `@visible-pages` | `Array` of page info for visible pages tracked by the `IntersectionObserver`. | `scrollConfiguration` is engaged. |
| Resize Pages | `@resize-pages` | `Array` of page info for resized pages tracked by the `ResizeObserver`.  See below | `resizeConfiguration` is engaged. |
| Resize Complete | `@resize-complete` | `Array` of page info similar to that sent with `@resize-pages`, but with the updated `scale`. See below. | After all the resize logic has completed. |

### Page Click

| Name | Type | Description |
|------|------|-------------|
| page | Page Info | the page information. |
| originalEvent | Event | the `Event` triggering the emit. |

### Command Complete

| Name | Type | Description |
|------|------|-------------|
| ok | boolean | `true` on success `false` on error. |
| command | Command | the `Command` instance completed. |
| result | any\|Error | the return value from `Command.execute` (if any) or the `Error` if there was an exception. |

### Resize Pages and Resize Complete

| Name | Type | Description |
|------|------|-------------|
| page | Page Info | the page information. |
| di | Number | delta inline direction size change. |
| db | Number | delta block direction size change. |
| upsize | Boolean | whether element is increasing in size from previous. |
| redrawCanvas | Boolean | settable by receiver; set to `true` to redraw the `canvas` layer. |
