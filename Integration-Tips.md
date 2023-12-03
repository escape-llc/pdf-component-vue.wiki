## Build

We encourage you to use `vite` for build if you are starting fresh; it is the recommended tool now.

## Peer Dependencies

It is important to match the `vue` dependency.  One of the goals is to be on latest versions; you should use `^3.3.4`.

If you are integrating with an older project, check `package.json`.

## `pdfjs` Objects

It is important to **not retain** instances of `pdfjs` objects, especially such that they get "converted" to being _reactive_.  The `vue` proxies do not work correctly with these objects.

If you must work with `pdfjs` objects, create a custom `Command` and submit it to the Command Port for execution, which provides a "safe" environment for this.  Be careful about "leaking" `pdfjs` objects back via the `Command` result.