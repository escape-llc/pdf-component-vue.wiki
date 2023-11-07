For the best resource usage, you **should** configure and use scroll management.  The use case is a scrolling "strip" of tiles, and you only want `pdfjs` to render pages "in or near" that element's "viewport".

The `ScrollManagement` class is a passthrough of `IntersectionObserver` constructor parameters, plus the `triggerTime`:

* `root` DOM element or `undefined`
* `rootMargin` CSS syntax additional margin for tracking
* `triggerTime` number of MS to defer processing while callbacks are received

You **must** invoke scroll management between after mounting (`$el` is valid) or from within the `@loaded` event.  Your component's DOM element `$el` **must** be valid at the time you do this!  Invoke scroll management by setting the `scrollConfiguration` prop to an instance of `ScrollConfiguration`.  This is a pass-through of the `options` used with the `IntersectionObserver` constructor.

As long as the `IntersectionObserver` continues to send callbacks, the trigger is deferred.  Once callbacks stop, the trigger timeout fires and the `$emit` is made.

Once this step is complete, the component establishes an `IntersectionObserver` and emits `visible-pages` events back to you.  You **should** respond to these by setting the `pageManagement` prop to an appropriate instance of `PageManagement_UpdateRange` that covers the visible pages, plus some "extra" so the user does not see pages "pop in" as they enter the visible region.

See Faux Viewer Demo for how this is done.  It uses reactivity and `computed` to keep the `pageManagement` set as needed.  It also demonstrates how to use multiple instances of the component. We create a viewer-like experience, with scrolling thumbnails and a full-page view.  For extra credit, we also render the document outline if present.