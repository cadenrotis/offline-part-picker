# Offline Part Picker

A static, local-first PC part picker, modelled on [PCPartPicker](https://pcpartpicker.com/). Assemble a **Build** from the shipped **Catalog**, add a **Custom Part** when the catalog doesn't have what you need, and see each part's **Price**, the **Build Total**, and any **Compatibility Conflicts**.

No backend, no accounts, no network calls. Everything lives in the browser.

## Running it

The app is plain HTML, CSS, and JavaScript with no build step. ES modules don't load over `file://`, so serve the folder:

```sh
python -m http.server
```

Or open the folder in VS Code and use the Live Server extension.

## Tests

```sh
node --test
```

No dependencies. The compatibility rules and the build/storage logic are pure functions, so they run in Node without a browser.

## Scope

In scope: nine **Part Categories** (CPU, CPU Cooler, Motherboard, Memory, Storage, GPU, Case, Power Supply, Monitor), seven **Compatibility Rules**, multiple named **Builds**, and generic **Custom Parts**.

Out of scope: price comparison, retailer links, stock, accounts, sharing, export/import, part images, and conflict overrides. See `docs/adr/` for the reasoning behind each.

## Docs

- `GLOSSARY.md` — the domain vocabulary
- `docs/adr/` — architecture decisions
- `AGENTS.md` — conventions for agents working in this repo
