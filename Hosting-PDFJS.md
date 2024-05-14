> Starting with package `0.7.0` we are not bundling `pdfjs` in our package.  You must host it in your application.

This provides you with the freedom to:

* Use either version `3.11.174` or any `4.x` of `pdfjs`.
* Keep `pdfjs` upgraded without relying on updates from our package.
* Package `pdfjs` with your bundler, or pull from a CDN.

## Differences Between v3 and v4
### Operational
The main operational difference between v4 and v3 is there is _no more SVG Rendering_, it has been removed!

If you are depending on SVG Rendering, use v3 and follow the instructions below for hosting it.

### Packaging
Unfortunately, when `pdfjs` version 4 came out, the packaging technology changed, and you can no longer import it the same way as in all earlier versions of this package.  This is what ultimately got us to unbundle `pdfjs` from our package.

Another major difference in packaging is that v4 uses `mjs` for file extensions, where v3 uses the `js` file extension.  This is important in URLs.

Since we only support `vite` builds, this means that syntactically different code is required to use v4.  Specifically, you must use *dynamic imports* which supports the top-level `await` context required to correctly load the `pdfjs` modules.

> If you are not using `vite` the syntax for dynamic imports and referring to local bundles may be different.  Consult your tooling documentation.

## Viewer Module
If you wish to forgo Annotation Layer support to save resources, you may omit loading the `pdfjs-dist/web` module and pass `undefined` in the options to `usePdfjs` (see below).

## Hosting `pdfjs` v4
In your `main.js` or whatever your entry point is, this is where you initialize things.

The main point to notice is how to import the `pdfjs` modules; use the exact `await import()` syntax shown.

``````
import { createApp } from 'vue'
import App from './App.vue'
import { usePdfjs } from 'pdf-component-vue'

const app = createApp(App)

// PDFJS v4 must configure like this
// import modules from the local bundle
const bundle_v4 = {
	pdfjs: await import(/* @vite-ignore */new URL("pdfjs-dist/build/pdf.min.mjs", import.meta.url)),
	viewer: await import(/* @vite-ignore */new URL("pdfjs-dist/web/pdf_viewer.mjs", import.meta.url)),
}
bundle_v4.pdfjs.GlobalWorkerOptions.workerSrc = new URL("pdfjs-dist/build/pdf.worker.min.mjs", import.meta.url);

// provide PDFJS modules to the Application
app.use(usePdfjs, bundle_v4)

app.mount('#app')
``````

Notice in this example the dreaded `workerSrc` is set in your code.  You may also pass the `workerSrc` to the `usePdfjs` options for the same effect.

Also notice we used the `@vite-ignore` control comment; this prevents `vite` from complaining about the dynamic import.

### Hosting v4 from CDN
If your application code is not directly using `pdfjs`, you have the option of importing it from a CDN, so it is not part of your bundle.  The only difference is you provide a complete URL in the options.

``````
...
// import v4 modules from a CDN
const unpkg_v4 = {
	pdfjs: await import("https://unpkg.com/pdfjs-dist@4.0.379/build/pdf.min.mjs"),
	viewer: await import("https://unpkg.com/pdfjs-dist@4.0.379/web/pdf_viewer.mjs"),
	workerSrc: "https://unpkg.com/pdfjs-dist@4.0.379/build/pdf.worker.min.mjs"
}
...
// provide PDFJS modules to the Application
app.use(usePdfjs, bundle_v4)
``````

In this example we chose `unpkg.com`.

### Hosting from `public`
You also have the option of including the `pdfjs` bundled modules in your `public` folder, and accessing them by "absolute" URL ("/pdf.min.mjs") in your application, the same way as a CDN.

### Canvas Fallback
If you attempt to use the `SVG` Render Mode when hosting v4, the component silently uses `CANVAS` mode, because `SVG` is not supported.

### Hosting `v4.1.x` and Higher
Starting with this version, the `workerSrc` property is now forced to be a `string`; you may no longer pass in a URL.

The fix here is straightforward:

``````
bundle_v4.pdfjs.GlobalWorkerOptions.workerSrc = new URL("pdfjs-dist/build/pdf.worker.min.mjs", import.meta.url).toString();
``````

## Hosting `pdfjs` v3
This uses the "static" `import` syntax we know and love.

``````
import { createApp } from 'vue'
import App from './App.vue'
import { usePdfjs } from 'pdf-component-vue'

const app = createApp(App)

// PDFJS v3 must configure like this
import * as pdfjs from "pdfjs-dist/build/pdf.min.js";
import * as viewer from "pdfjs-dist/web/pdf_viewer.js";
const bundle_v3 = {
	pdfjs,
	viewer,
	workerSrc: new URL("pdfjs-dist/build/pdf.worker.min.js", import.meta.url)
}
// provide PDFJS modules to the Application
app.use(usePdfjs, bundle_v3)

app.mount('#app')

``````

Other than syntax, the setup is the same.  This example shows passing the `workerSrc` into the `usePdfjs` function.

> You may call the `usePdfjs` function directly, or pass it to the `Vue.app.use()` function with the same effect.