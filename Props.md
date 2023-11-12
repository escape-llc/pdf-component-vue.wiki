This page documents the component's properties.

A property labeled as "reactive" means the component uses `$watch` on the property, and recalculates the rendering upon change.

## id (`String`)
The DOM `id` of the document container element.  Also used to create DOM `id` of each page container element.

## sizeMode (`Number`)
Sets the size mode used to render tiles.  Must be either `WIDTH` or `HEIGHT`.

* `WIDTH` - size tile to container width; height is calculated from aspect ratio.
* `HEIGHT` - size tile to container height; width is calculated from aspect ratio.

## source (`Object`, `String`, `URL`, `Uint8Array`)
Sets the PDF source.  This is passed directly to `pdfjs` so it may be any type accepted by `pdfjs` for a document source.

> This property is *reactive*.

## tileConfiguration (`TileConfiguration`)
Sets the tile configuration.  Leave unset for "continuous" pages.

> This property is *reactive*.

## pageManagement (`PageManagement`)
Sets the page management configuration.

> This property is *reactive*.

## resizeConfiguration (`ResizeConfiguration`)
Sets the resize configuration.  The component uses an internal `ResizeObserver` to track.

> This property is only checked during DOM Changeover operations.

## scrollConfiguration (`ScrollConfiguration`)
Sets the scrolling configuration.  The component uses an internal `IntersectionObserver` to track.

> This property is only checked during DOM Changeover operations.  You must use an appropriate DOM element for scroll tracking, i.e. the one handling the `overflow`.

The easiest way to accomplish this is to handle the `@loaded` emit and then set the `scrollConfiguration` at this time; see the Faux Viewer demo for details.

## scale (`Number`)
Desired ratio of canvas size to document size.

> This property is *reactive*.
> Not implemented at this time.

## rotation (`Number`)
Document rotation in degrees.  Must be multiple of 90 degrees.  Each page MAY be rotated independently; it is combined with this value.

> This property is *reactive*.
> Not implemented at this time.

## usePageLabels (`Boolean`) `true`
Whether to obtain and use the PDF's page labels.  Not every document contains page labels.  If no labels are found, the page number is used.

## imageResourcesPage (`String`)
Path for annotation icons, including trailing slash.

## textLayer (`Boolean`)
## annotationLayer (`Boolean`)
Whether to render the given layer.  Not every document contains text or annotations.

## pageContainerClass (`String`, `Function`)
The CSS class(es) to apply to each page container element.  If `Function` it is passed the page info.  You must use `:deep` with scoped CSS.

## canvasClass (`String`)
## textLayerClass (`String`)
## annotationLayerClass (`String`)
The CSS class(es) to apply to the `pdfjs` rendering layers.  You are responsible for styling these so they directly overlay each other.  You must use `:deep` with scoped CSS.
