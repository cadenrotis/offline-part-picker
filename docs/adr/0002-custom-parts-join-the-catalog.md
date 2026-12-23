# Custom Parts join the Catalog

A **Custom Part** is a **Part** the user defines because the shipped **Catalog** doesn't have it. Once defined, it joins the **Catalog** and is available to every later **Build**, rather than belonging only to the **Build** it was added to.

This makes the **Catalog** mutable at runtime: it is the shipped **Parts** plus whatever the user has added. The alternative — a **Custom Part** scoped to one **Build** — would mean re-entering the same part for every **Build** that needs it, which is the exact friction the feature exists to remove.

## Considered Options

- **Session-scoped Custom Parts.** Rejected: the user re-enters the same part for every **Build**.
- **Explicit promotion into the Catalog.** Rejected as ceremony that buys nothing in a single-user, local-first app with no sharing or review step.

## Amendment

The decision above — that a **Custom Part** joins the **Catalog** rather than being scoped to one **Build** — stands unchanged. What changed is what a **Custom Part** *is*.

This ADR originally assumed a **Custom Part** was a **Part**: a component in exactly one **Part Category**, carrying that category's specs, and therefore participating in **Compatibility Rules** like any shipped **Part**. That is no longer the model. A **Custom Part** is now a name and a **Price** with no **Part Category** and no specs.

The reason is that the specs are the expensive part of the feature. Asking a user to supply a socket, a memory type, a length in millimetres, and a TDP before they can record a part they already own is a form that most users will abandon. A name and a price is a form they will finish.

The consequence is deliberate and worth stating plainly: **a Custom Part never participates in a Compatibility Rule.** A custom "RTX 5090" will sit in a Mini-ITX case without complaint, because there is nothing on the part to compare against the case's maximum GPU length. A **Custom Part** is a price line item, not a checked component.

This is reversible. The alternative — per-category **Custom Parts** with spec fields — is the design this amendment rejects, and adopting it later means adding a category and a spec schema to the custom part form, not restructuring the **Catalog**.

## Considered Options

- **Per-category Custom Parts with specs.** Rejected: the spec form is the friction that stops users finishing it, and the payoff is a compatibility check on a part the user already owns and has already fitted.
- **Both: per-category Custom Parts plus a generic bucket.** Rejected as two mechanisms for one need, with the generic bucket being the one that gets used.
