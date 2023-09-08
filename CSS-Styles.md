This page describes how to style the elements of the layout for best effect.

## Size Mode
Certain aspects of your CSS depend on the size mode you are using:

* `WIDTH` - use full width and calculate the height based on page aspect ratio.
* `HEIGHT` - use full height and calculate the width based on page aspect ratio.

Typically you set the size mode's dimension (e.g. `width`) to a finite value, e.g. `120px` or `100%` and the opposing dimension to `auto`.

## Document Container
This element is the top-level container, and this is where you define your CSS `grid` properties.

The HTML `class` attribute is treated as passthrough; the component does not interpret it or attempt to set the `class` on the top-level HTML element in the template.

## Page Container
Each page container occupies a grid cell in your `grid` layout.  There is a slot for additional content you can place in the cell, e.g. the page label.

You must style the page container as a one-by-one `grid`.

### Page ID
The component creates the HTML `id` attribute for each page container, using the `id` prop and the page number, e.g. `my-pdf-page-N`.  The most convenient use of these is for "fragment" navigation to a specific page, which preserves the history stack for the user.

## Page Stack
This is the only place where `pdfjs` leaks through.  You must style the page "stack":

* Page Image
* Text Layer
* Annotation Layer

These 3 HTML elements must stack directly on top of each other.  Other components use the `position` CSS for this, but we choose to leverage the CSS `grid` ability to do this simply by assigning all layers to the same grid cell.