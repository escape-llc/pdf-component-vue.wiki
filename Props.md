This page documents the component's properties.

## id (`String`)
The DOM `id` of the document container element.  Also used to create DOM `id` of each page container element.

## sizeMode (`Number`)
Sets the size mode used to render tiles.  Must be either `WIDTH` or `HEIGHT`.

* `WIDTH` - size tile to container width; height is calculated from aspect ratio.
* `HEIGHT` - size tile to container height; width is calculated from aspect ratio.

## source (`Object`, `String`, `URL`, `Uint8Array`)
Sets the PDF source.  This is passed directly to `pdfjs` so it may be any type accepted by `pdfjs` for a document source.

This property is *reactive*.

## tileConfiguration (`TileConfiguration`)
Sets the tile configuration.  Leave unset for "continuous" pages.

This property is *reactive*.

## pageManagement (`PageManagement`)
Sets the page management configuration.

This property is *reactive*.

## scale (`Number`)
Document scale.

> Not implemented at this time.

## rotation (`Number`)
Document rotation in degrees.  Must be multiple of 90 degrees.

> Not implemented at this time.

## usePageLabels (`Boolean`) `true`
Whether to obtain and use the PDF's page labels.  Not every document contains page labels.  If no labels are found, the page number is used.

## imageResourcesPage (`String`)
Full path to image resources for annotations.

## textLayer (`Boolean`)
## annotationLayer (`Boolean`)
Whether to render the given layer.  Not every document contains text or annotations.

## pageContainerClass (`String`, `Function`)

