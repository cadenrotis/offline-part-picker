# Prices are integer cents

A **Price** is stored as an integer number of cents. The **Build Total** is the sum of those integers. Division by 100 happens only when formatting for display, as `$1,299.99`.

## Considered Options

- **Decimal dollars as a float.** Rejected: `0.1 + 0.2` is `0.30000000000000004`, and a **Build Total** is exactly the kind of sum where that shows up as a total that is a cent off. The bug is invisible until it is embarrassing.
- **A decimal library.** Rejected: a dependency, for arithmetic that integers already do correctly.

## Consequences

- Every **Price** in the catalog is written as an integer — `129999`, not `1299.99`. This is easy to get wrong by hand, so the catalog's comments state the dollar figure next to the integer.
- Formatting is one function, and it is the only place that divides by 100.
- Currency is USD. There is no currency selection, and no locale handling beyond `Intl.NumberFormat`.
