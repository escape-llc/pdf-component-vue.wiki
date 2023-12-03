This page describes how to style the elements of the layout for best effect.

## Size Mode
Certain aspects of your CSS depend on the size mode you are using:

* `WIDTH` - use full width and calculate the height based on page aspect ratio.
* `HEIGHT` - use full height and calculate the width based on page aspect ratio.

Typically you set the size mode's dimension (e.g. `width`) to a finite value, e.g. `120px` or `100%` and the opposing dimension to `auto`.

## Use Scoped CSS
Everything is geared to work with scoped CSS.  Failure to use `style scoped` may result in your CSS not being correctly applied to the generated DOM elements.

## Use `:deep`
In order to get `scoped` styles applied to "interior" elements of the layout, you must use the `:deep` operator on your CSS for the page container and individual page elements.  Failure to do this causes the CSS to not get applied.  Alternatively you may use un-scoped styles and not `:deep`.

~~~~~~
:deep(.page-container) {
	display: grid;
	grid-template-columns: 100%;
	grid-template-rows: 100%;
	background: transparent;
	margin:auto;
	box-sizing: content-box;
	box-shadow: 0 1px 4px 2px rgba(0, 0, 0, 0.25);
	overflow: hidden;
	height: 100%;
	contain: content;
}
~~~~~~

## `box-sizing`
Depending on your needs, you may use either `content-box` or `border-box` for the CSS `box-sizing` attribute.  If you plan to manipulate the border CSS, you should use `content-box` so the border is not included.  See Demo 3, which "highlights" the selected page via CSS.

## CSS Containment
To provide additional performance hint to the browser, you should add the `contain: content` to your CSS for page containers (see above).

## Document Container
This element is the top-level container, and this is where you define your CSS `grid` properties.

The HTML `class` attribute is treated as passthrough; the component does not interpret it or attempt to set the `class` on the top-level HTML element in the template.

### `WIDTH` Mode
When you want the CSS `height` to be `auto` (calculated from aspect ratio and width), use `WIDTH` mode.  The following CSS demonstrates how to set up the document container.

~~~~~~
.document-container {
	display: grid;
	grid-template-columns: 1fr;
	grid-template-rows: 1fr;
	row-gap: .5rem;
	margin: auto;
	margin-bottom: 2rem;
	box-sizing: border-box;
	height: auto;
	width:80vw;
}
~~~~~~

### `HEIGHT` Mode
When you want to present a fixed grid or other layout where the height is finite (not `auto`) and width calculated from aspect ratio and the container's height, use `HEIGHT` mode.  The following CSS demonstrates how to set up the document container.

~~~~~~
.document-container {
	display: grid;
	grid-template-columns: repeat(3,33%);
	grid-template-rows: repeat(2,50%);
	row-gap: .5rem;
	column-gap: .5rem;
	margin: auto;
	box-sizing: border-box;
	height: 70vh;
	width: 80vw;
}
~~~~~~

This style from Demo 2 sets up a 2-row by 3-column grid with fixed size.

## Page Container
Each page container occupies a grid cell in your `grid` layout.  There is a slot for additional content you can place in the cell, e.g. the page label.

You must style the page container as a one-by-one `grid`.

### Page ID
The component creates the HTML `id` attribute for each page container, using the `id` prop and the page number, e.g. `my-pdf-page-N`.  The most convenient use of these is for "fragment" navigation to a specific page, which preserves the history stack for the user.

## Page Stack
This is the only place where `pdfjs` leaks through.  You **should** style the page "stack" as a one-by-one `grid` (see below).

* Canvas Layer
* Text Layer
* Annotation Layer

These 3 HTML elements **must** stack _directly on top of each other_.  Other's components use the `position` CSS for this, but we leverage the CSS `grid` ability to do this simply by assigning all layers to the same grid cell.

~~~~~~
:deep(.page-stack) {
	grid-area: 1 / 1 / 1 / 1 !important;
	box-sizing: content-box;
	background: transparent;
	width:100%;
}
~~~~~~