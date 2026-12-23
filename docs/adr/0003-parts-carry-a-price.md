# Parts carry a price; price comparison stays out of scope

A **Part** carries a **Price**, and a **Build** shows a **Build Total**. This is distinct from price *comparison* — showing one **Part** at several retailers — which ADR-0001 keeps out of scope. A **Part** having a single **Price** needs no network, no backend, and no credentials.

This narrows ADR-0001's consequence that "any future price or stock feature must be a separate, explicitly opt-in surface rather than a change to the core app." A **Price** on a **Part** is a change to the core app, and we are making it deliberately: ADR-0001's objection was to retailer data that rots, not to prices as such.

## Considered Options

- **No prices at all.** Rejected: a **Build Total** is a main reason to assemble a **Build** in one place.
- **Price comparison across retailers.** Still rejected, per ADR-0001.
