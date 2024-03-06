> Starting with package `0.7.0` we are not bundling `pdfjs` in our package.  You must host it in your application.

This provides you with the freedom to:

* Use either version `3.11.174` or any `4.x` of `pdfjs`.
* Keep `pdfjs` upgraded without relying on updates from our package.
* Package `pdfjs` with your bundler, or pull from a CDN.

## Differences Between v3 and v4
Unfortunately, when `pdfjs` version 4 came out, the packaging technology changed, and you can no longer import it the same way as in all earlier versions of this package.

Since we only care about `vite` based builds, this means that syntactically different code is required to use v4.  Specifically, you must use *dynamic imports* which supports the top-level `await` context required to correctly load the `pdfjs` modules.

## Hosting in `pdfjs` v4
In your `main.js` or whatever your entry point is, this is where you initialize things.

The main point to notice is how to import the `pdfjs` modules; use the exact `await import()` syntax shown.

``````
import './assets/main.css'

import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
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
usePdfjs(app, bundle_v4)

app.use(router)
app.mount('#app')
``````

Notice in this example the dreaded `workerSrc` is set in your code.  You may also pass the `workerSrc` to the `usePdfjs` options for the same effect.

Also notice we used the `@vite-ignore` control comment; this prevents `vite` from complaining about the dynamic import.
