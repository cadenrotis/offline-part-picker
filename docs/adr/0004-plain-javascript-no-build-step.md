# Plain JavaScript, no build step

The app is plain HTML, CSS, and JavaScript. ES modules loaded directly by the browser, no bundler, no transpiler, no framework, and no type checking. `package.json` exists only as a manifest — `"type": "module"` so Node treats `.js` files as modules, and a `test` script — and declares zero dependencies.

This is a learning exercise. The point is to write HTML, CSS, and DOM code by hand and to understand what the browser actually does with the files. A build step would put a tool between the source and the running app, and the tool would become the thing being learned.

## Considered Options

- **Vite + TypeScript.** Rejected: it hides the fundamentals behind a dev server and a bundler, which is the opposite of the goal.
- **TypeScript compiled by `tsc` alone, no bundler.** Rejected as a middle path that still puts a compiler between the source and the browser, for a project whose domain is small enough that the compiler earns little.
- **JSDoc type annotations with `checkJs: true`.** Rejected for now, but this is the escape hatch. It gives editor type checking with no build step, because the browser runs the same file the editor checks. Adopting it means adding a `jsconfig.json` and annotations, not restructuring anything.

## Consequences

- **Nothing type-checks the code.** A `socket` compared against a `wattage` is a silent bug that no tool will catch. The tests in `test/` are the only correctness net, which is why they cover every rule's passing case, failing case, and boundary rather than being smoke tests.
- ES modules do not load over `file://`, so the app must be served. `python -m http.server` or the VS Code Live Server extension.
- The files the browser runs are the files in `src/`. There is no `dist/`, and no step between editing a file and reloading the page.
- Adding a dependency later means adding a `node_modules` and a reason. The default is no dependencies.
