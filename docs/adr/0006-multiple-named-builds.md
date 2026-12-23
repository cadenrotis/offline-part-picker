# Multiple named Builds

The app holds several **Builds**, each with a name. A user can create, rename, delete, and switch between them, and each row in the build list shows its **Build Total**. Exactly one **Build** is current at a time.

## Considered Options

- **A single Build.** Rejected: comparing two builds — one cheaper, one faster — is a normal thing to want, and the storage shape that supports several costs nothing extra.
- **Viewing several Builds side by side.** Rejected: it multiplies the UI for a comparison the user can do by switching between two tabs.

## Consequences

- Storage holds an array of **Builds** plus a `currentBuildId`, rather than one **Build**. Adding the switcher later would have been a change to the storage layer, so it is built in from the start.
- **Build** ids come from `crypto.randomUUID()`.
- The app never has zero **Builds**. First load creates one empty **Build** named "My Build", and deleting the last **Build** immediately creates a fresh empty one. This removes a whole class of empty-state handling.
- Duplicating a **Build** is out of scope for v1. It is a copy of a stored object, so it is cheap to add later.