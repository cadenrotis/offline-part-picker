# Tests run on node --test, and cover no DOM

Tests use Node's built-in test runner: `node --test`, zero dependencies, no configuration. Test files import the same ES modules the browser loads.

The suite covers the compatibility rules, the build operations, and the storage layer. It does not cover rendering or DOM behaviour.

## Considered Options

- **Vitest.** Rejected: a dependency and a config file, for a runner whose main advantage — a DOM environment — this project deliberately does not need.
- **No tests.** Rejected: ADR-0004 leaves the project with no type checking, so tests are the only thing that catches a mismatched field or an off-by-one threshold.
- **DOM tests.** Rejected: they would require a DOM environment, which means a dependency, and they would test the one layer that holds no logic.

## Consequences

- Every **Compatibility Rule** gets a passing case, a failing case, and its boundary. The wattage rule's 80% threshold is tested at exactly 80%, because that is where an off-by-one hides.
- `buildTotal` is tested in cents, including a build with no parts.
- Replacing an occupied **Part Category** is tested, since it is the one build operation with a decision in it.
- The storage layer is tested for a round trip, for missing data, and for corrupt data. It takes the storage object as a parameter rather than reaching for `localStorage`, so tests pass a fake.
- `render.js` and `main.js` are the only untested files, and they are the only files that touch the browser. If a test ever seems to need the DOM, that is a signal that logic has leaked out of `rules.js` or `build.js`.