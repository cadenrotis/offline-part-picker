# Custom Parts join the Catalog

A **Custom Part** is a **Part** the user defines because the shipped **Catalog** doesn't have it. Once defined, it joins the **Catalog** and is available to every later **Build**, rather than belonging only to the **Build** it was added to.

This makes the **Catalog** mutable at runtime: it is the shipped **Parts** plus whatever the user has added. The alternative — a **Custom Part** scoped to one **Build** — would mean re-entering the same part for every **Build** that needs it, which is the exact friction the feature exists to remove.

## Considered Options

- **Session-scoped Custom Parts.** Rejected: the user re-enters the same part for every **Build**.
- **Explicit promotion into the Catalog.** Rejected as ceremony that buys nothing in a single-user, local-first app with no sharing or review step.
