> Available in `0.3.0` and later.

To engage the auto-resize features, you must supply an instance of `ResizeConfiguration` to the `resizeConfiguration` prop, before the first render of DOM elements, on or before the `@loaded` event.

When activated, the component manages a `ResizeObserver` to `$emit` information back via `@resize-pages`.  You are not required to handle this event if you accept the default action (see below).

* `deltaInline` how many pixel change to tolerate before triggering.
* `deltaBlock` how many pixel change to tolerate before triggering.
* `triggerTime` how many MS to defer before triggering.

As long as the `ResizeObserver` continues to send callbacks, the trigger is deferred.  Once callbacks cease, the resize data is calculated and `$emit` is triggered.  If either dimension has exceeded the delta given, it is considered "resized" and is processed.

If you arrange to receive this event, you have the opportunity to alter the `redrawCanvas` flags for each page reported, because `$emit` is synchronous.  Upon return from `$emit` the flags are checked and handled as indicated. By default, a redraw occurs on upsize only, to avoid "fuzziness" of the image at the larger size.

Regardless of `canvas` redrawing, the other `pdfjs` layers are automatically handled (via their custom CSS properties).