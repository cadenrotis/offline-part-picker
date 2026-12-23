# Local-first, no network calls

The app is a static, local-first PC part picker: it ships a small **Catalog**, lets users add their own **Custom Parts**, and performs no network calls at runtime. There is no backend, no accounts, and no persistence beyond the browser.

This is deliberate and load-bearing. The obvious alternative — fetching live prices and stock from retailer APIs, which is what the site this project is modelled on does — was rejected because it would require a backend, credentials, and a scraping or partner-API dependency that would rot. Price comparison and retailer data are therefore out of scope for the runtime, not merely unimplemented.

## Considered Options

- **Live retailer price comparison via APIs or scraping.** Rejected: needs a backend and credentials, and breaks whenever a retailer changes its markup. The README once described price comparison as a goal; this ADR records that it is not a runtime goal.
- **A hosted catalog service.** Rejected: reintroduces the backend the project exists to avoid.

## Consequences

- The shipped **Parts** are a static asset, so adding one means editing it and shipping a new build. **Custom Parts** are added at runtime instead — see ADR-0002.
- Any future price *comparison* or stock feature must be a separate, explicitly opt-in surface rather than a change to the core app. A **Part** carrying a single **Price** is in scope — see ADR-0003.
