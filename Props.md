This page documents the component's properties.

A property labeled as "reactive" means the component uses `$watch` on the property, and recalculates the rendering upon change.

## HTML DOM Updates

During the component's lifecycle, there are specific times that the DOM updates (specifically DOM element list):

* Initial load (setting the `source`) render pass establishes the initial list of rendered pages.
* When any "reactive" prop (like `pageManagement`) changes, triggers a render pass establishes (another) list of rendered pages.  Zone transitions can trigger page DOM mount/unmount.
* A page transitioning to `HOT` causes text and/or annotation layers to mount/unmount if configured.

Unless you are using the `tileConfiguration` and "paging", the DOM (element list) established from initial load is static, e.g. it rendered the entire document.  The resize and scroll features only update the existing DOM, e.g. element attributes.

In either case, the component uses the `vue` method `nextTick` at a specific point, "DOM Switchover" because `vue` examines the reactive state (page list) and mount/unmount elements as necessary.  The component tracks all these via `ref` in the `template`.  These in turn drive the "zone" transitions etc.

This is also the event where any "observers" have their bookkeeping managed as well.  This is also the time the `xxxConfiguration` props are used for `resize` and `scroll` these are *not* reactive.

Props noted as "reactive" do trigger a render cycle, which may or may not cause DOM update.

## Table of Props

### Notes
* R - property is reactive.
* D - property is only checked during DOM Changeover operations.
* N - Not implemented at this time.

| Name     | Type   | Note  | Description |
|----------|--------| :---: |-------------|
| id       | String |      | The DOM `id` of the document container element.  Also used to create DOM `id` of each page container element. |
| sizeMode | Number |      | Set the size mode used to render tiles.  Must be either `WIDTH` or `HEIGHT`. `WIDTH` - size tile to container width; height is calculated from aspect ratio. `HEIGHT` - size tile to container height; width is calculated from aspect ratio. |
| source   | Object, String, URL, Uint8Array | R | Set the PDF source.  This is passed directly to `pdfjs` so it may be any type accepted by `pdfjs` for a document source. |
| tileConfiguration | `TileConfiguration` | R | Set the tile configuration.  Leave unset for "continuous" pages. |
| pageManagement  | `PageManagement` | R | Set the page management configuration. |
| resizeConfiguration | `ResizeConfiguration` | D | Set the resize configuration.  The component uses an internal `ResizeObserver` to track. |
| scrollConfiguration | `ScrollConfiguration` | D | Set the scrolling configuration.  The component uses an internal `IntersectionObserver` to track. Use an appropriate DOM element for scroll tracking, i.e. the one handling the `overflow`. The easiest way to accomplish this is to handle the `@loaded` emit and then set the `scrollConfiguration` at this time; see the Faux Viewer demo for details. |
| commandPort | `Command` | R | Submit a `Command` for execution.  Uses `setTimeout` to execute on a new unit-of-work. Each `Command` execution emits `@command-complete` with the outcome. Added in `0.4.0` |
| scale  | Number | RN | Desired ratio of canvas size to document size. |
| rotation | Number | RN | Document rotation in degrees.  Must be multiple of 90 degrees.  Each page MAY be rotated independently; it is combined with this value. |
| usePageLabels | Boolean `true` |  | Whether to obtain and use the PDF's page labels.  Not every document contains page labels.  If no labels are found, the page number is used. |
| imageResourcesPage | String |  | Path for annotation icons, including trailing slash. |
| textLayer | Boolean |   | Whether to render the given layer.  Not every document contains text or annotations. |
| annotationLayer | Boolean |   | Whether to render the given layer.  Not every document contains text or annotations. |
| pageContainerClass | String, Object, Array, Function |   | The CSS class(es) to apply to each page container element.  If `Function` it is passed the page info.  You must use `:deep` with scoped CSS. This property has the same semantics as the `:class` property.  If `Function` it may return any value compatible with `:class` semantics. |
| canvasClass | String |   | The CSS class(es) to apply to the `pdfjs` rendering layers. |
| textLayerClass | String |   | The CSS class(es) to apply to the `pdfjs` rendering layers. |
| annotationLayerClass | String |   | The CSS class(es) to apply to the `pdfjs` rendering layers.  You are responsible for styling these so they directly overlay each other.  You must use `:deep` with scoped CSS. |
