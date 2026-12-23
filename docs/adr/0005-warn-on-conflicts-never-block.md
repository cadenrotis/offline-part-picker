# Warn on conflicts; never block

A **Build** may hold a **Compatibility Conflict**. The app never prevents one. When a **Part** is added or replaced, the whole **Build** is validated and any **Compatibility Conflict** is shown — a persistent panel listing each conflict, plus inline highlighting on the offending **Parts**. The **Build Total** keeps showing regardless.

Conflicts are found by validating the whole **Build** in one pass, not by checking the new **Part** against each existing one as it is added.

## Considered Options

- **Block the conflicting Part.** Rejected: hostile mid-build. A user assembling a build in any order would be stopped by a rule they may be about to resolve by changing a different part.
- **Warn only at selection time, transiently.** Rejected: a **Build** can be silently broken. Add a GPU, then later swap the case, and the transient warning is long gone while the conflict is still there.
- **Pairwise checks as parts are added.** Rejected: it cannot see conflicts that only appear once a third **Part** is present, and it duplicates state that the whole-build pass derives.

## Consequences

- The conflict list is a pure function of the **Build**, which makes it directly testable: given this **Build**, expect these conflicts.
- A conflict message names both **Parts** and the rule — "RTX 4090 is 336 mm; Fractal North supports up to 300 mm" rather than "GPU conflict".
- There is no override mechanism. An override would be a second way to express the same thing the warning already expresses, and the warning already does not block.
- A **Custom Part** cannot produce a conflict, because it carries no specs. See ADR-0002's amendment.