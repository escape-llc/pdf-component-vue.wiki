## Build

We encourage you to use `vite` for build if you are starting fresh; it is the recommended tool now.

## Peer Dependencies

It is important to match the `vue` dependency.  One of the goals is to be on latest versions; you should use `^3.3.4`.

If you are integrating with an older project, check `package.json`.

## `pdfjs` Objects

It is important to **not retain** instances of `pdfjs` objects, especially such that they get "converted" to being _reactive_.  The `vue` proxies do not work correctly with these objects.

If you must work with `pdfjs` objects, create a custom `Command` and submit it to the Command Port for execution, which provides a "safe" environment for this.  Be careful about "leaking" `pdfjs` objects back via the `Command` result.

## Reactivity

Each major feature has a prop that configures it, e.g. Scroll Management.  These props are "reactive" but not "deep", meaning you must replace the entire instance for the component to respond correctly.  This is not usually a problem, because a feature's configuration is meant to be changed atomically (as a unit) not "piecemeal" (by property).

The simplest way to handle this is using `computed` state that returns the feature configuration, built up from other reactive state.  See the demos for more details.