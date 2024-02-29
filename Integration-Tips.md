## Build

We encourage you to use `vite` for build if you are starting fresh; it is the recommended tool now.

## Peer Dependencies

It is important to match the `vue` dependency.  One of the goals is to be on latest versions; you should use `^3.3.4`.

If you are integrating with an older project, check `package.json`.

## `pdfjs` Hosting
Starting in package `0.7.0` you must `import` the `pdfjs` bundles from your application's scope.  This should happen in the `main.js` or whatever module is bootstrapping your VueJS application.

In that module, you call the `usePdfjs()` function from our package, passing it the resolved modules.  See below.

```
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import { usePdfjs } from 'pdf-component-vue'

const app = createApp(App)

// import modules from the local bundle
const bundle = {
	pdfjs: await import(/* @vite-ignore */new URL("pdfjs-dist/build/pdf.min.mjs", import.meta.url)),
	viewer: await import(/* @vite-ignore */new URL("pdfjs-dist/web/pdf_viewer.mjs", import.meta.url)),
	workerUrl: new URL("pdfjs-dist/build/pdf.worker.min.mjs", import.meta.url)
}
/*
// import modules from a CDN
const unpkg = {
	pdfjs: await import("https://unpkg.com/pdfjs-dist@4.0.379/build/pdf.min.mjs"),
	viewer: await import("https://unpkg.com/pdfjs-dist@4.0.379/web/pdf_viewer.mjs"),
	workerUrl: "https://unpkg.com/pdfjs-dist@4.0.379/build/pdf.worker.min.mjs"
}
*/

// provide PDFJS modules to the Application
usePdfjs(app, bundle)

app.use(router)
app.mount('#app')
```

The `usePdfjs` function employs the Vue provide/inject mechanism to expose these modules to the rest of your application, and in particular, the `PdfComponent` instances.  If the `inject` is not found, a fatal error is generated, and the component does not render.  You are free to use `inject` in your own components to access the `pdfjs` module.

```
<script setup>
import { inject } from "vue"
...
import { pdfjsDistSymbol } from "pdf-component-vue";
const pdfjs = inject(pdfjsDistSymbol)
const pversion = pdfjs.version
...
</script>
```

## `pdfjs` Objects

It is important to **not retain** instances of `pdfjs` objects, especially such that they get "converted" to being _reactive_.  The `vue` proxies do not work correctly with these objects.

If you must work with `pdfjs` objects, create a custom `Command` and submit it to the Command Port for execution, which provides a "safe" environment for this.  Be careful about "leaking" `pdfjs` objects back via the `Command` result.

## Reactivity

Each major feature has a prop that configures it, e.g. Scroll Management.  These props are "reactive" but not "deep", meaning you must replace the entire instance for the component to respond correctly.  This is not usually a problem, because a feature's configuration is meant to be changed atomically (as a unit) not "piecemeal" (by property).

The simplest way to handle this is using `computed` state that returns the feature configuration, built up from other reactive state.  See the demos for more details.

## `async` and `await`

Because the component makes heavy use of `async` and `await` and `Promise`, you **must** rely on the `emit` events for _timing of completion_ of key events, like `rendered` or `command-complete`.

## Custom CSS Variables
Both `pdfjs` and the component make use of CSS variables.  These are calculated per page, as each page may have different dimensions.

> In `0.5.0` these are declared in the CSS module via `@property`.

|Variable |Used By |Description |
|--------|-------|-----------|
| --scale-factor | pdfjs | Scales the text and annotation layers. |
| --scale-factor | component | Calculated per `sizeMode`.  Scales page container `div`, `canvas` and placeholder `div`. |
| --viewport-width | component | Declares the dimensions of the `pdfjs` viewport. |
| --viewport-height | component | Declares the dimensions of the `pdfjs` viewport. |
| --page-width | component | Declares the dimensions of the `pdfjs` page element. |
| --page-height | component | Declares the dimensions of the `pdfjs` page element. |

These variables are very convenient; they allow for "invariant" size expressions, and are less expensive to update.  The Resize Demo shows this in action.

The CSS Variables are updated at key points:

* DOM Switchover
  * If you are presenting a fixed set (all) pages, this happens exactly once.
  * If you are using `tileConfiguration` this happens when you change the start tile.
* Resize when `resizeConfiguration` is active

## Event Timelines

The component emits in specific sequences, depending on the reactive prop that initiates it.

### Loading

This timeline starts when you update the `source` prop with the location or contents of a PDF.

* `watch(source)` - triggers the loading sequence.
* `await` the `pdfjs` document `Promise`.
* if success, `emit(loaded)`.
* if `Error`, `emit(load-failed)`.
* prepare the context for initial render.
* DOM switchover.
* if success, `emit(rendered)`.
* on `Error`, `emit(render-failed)`.

### Render

This timeline starts subsequent to Loading when you update a reactive prop.

* `watch(reactive-prop)` - triggers the render sequence.
* prepare the context for incremental render.
* DOM switchover.
* if success, `emit(rendered)`.
* on `Error`, `emit(render-failed)`.

### Command Port

This timeline starts subsequent to setting the `commandPort` prop.

* component owner sets the `commandPort` prop to an instance of `Command`.
* `watch(commandPort)` - schedules the command via `setTimeout(...,0)`
* `setTimeout` callback sets up the `CommandExecuteContext` and calls the `execute()` and `await`s the result.
* `emit(command-complete)` with the result or `Error`.

### Resize Observer

This timeline starts subsequent to setting `resizeConfiguration` on the next DOM switchover.

* `ResizeObserver` callbacks occur.
* Trigger timer expires once callbacks stop.
* prepare the context for resize.
* `emit(resize-pages)`
* examine the `redrawCanvas` flags during the resize process.
* `emit(resize-complete)` with the results.

### Intersection Observer

This timeline starts subsequent to setting `scrollConfiguration` on the next DOM switchover.

* `IntersectionObserver` callbacks occur.
* Trigger timer expires once callbacks stop.
* prepare the context for scrolling.
* `emit(visible-pages)`
* in your handler, prepare an instance of `PageManagement_UpdateRange` and assign it to the `pageManagement` prop.
* because `pageManagement` is reactive, this begins a Render pass (see above).