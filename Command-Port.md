> Available in `0.4.0` and later.

To facilitate "doing stuff" with the component, most providers resort to methods you can access via a `ref` to the component.  Since one of our goals is to be `ref`-less, we must provide an equivalent mechanism.

> It is important not to retain a reference to any `pdfjs` objects, especially if it is "converted" to being reactive!

## Commands

Enter the `commandPort` prop and the `Command` base class.  Simply set a new value to the `commandPort` and it gets "scheduled" for execution, via a `setTimeout` call with timeout of zero.  This ensures everything is in a consistent state when the command executes.

## Execution Context

Commands are expected to be `async` so they are `await`ed.  When the `execute` method is called, you receive the `CommandExecuteContext` that provides limited access to the component's internal state.

* The `pdfjs` document (and anything you can do with it).
* Loading `pdfjs` pages.
* Obtaining page container DOM element.
* etc.

This is enough to provide an open-ended way to perform operations with `pdfjs`.

## Results

The return of the `execute` is captured and sent back via an `emit` of `command-complete`, along with status and error information, if any.  You must handle this event and process the result at that time.  Your handler must be able to fulfill any commands you submit to it.

If there is no `return` then `undefined` is sent as the result.

## Timing

When you can successfully execute a command is a consideration:

* `loaded` if you want to do stuff with the `pdfjs` document.
  * Commands submitted here are executed before the DOM is rendered, because load is `async`.
  * If you are updating "independent" UI elements, this is just fine.
* `rendered` if you want to do stuff with DOM elements.
  * The DOM is established when this `emit`s, so it is valid to access the elements.
  * If you want to position to a specific page, this is the earliest opportunity.