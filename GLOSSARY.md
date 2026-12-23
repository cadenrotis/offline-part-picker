# Custom PC Part Picker

A static, local-first PC part picker. A user assembles a **Build** from **Parts** in the **Catalog**, or defines a **Custom Part** when the **Catalog** doesn't have what they need.

## Language

### Parts

**Part**:
A single PC component that belongs to exactly one **Part Category**.
_Avoid_: Component, item, product

**Part Category**:
A classification of **Parts** by the role they play in a **Build** — CPU, motherboard, memory, storage.
_Avoid_: Type, slot, kind

**Catalog**:
The **Parts** available to a **Build**: those shipped with the app, plus any **Custom Parts** the user has defined.
_Avoid_: Inventory, library, database

**Custom Part**:
A **Part** the user defines because it isn't in the **Catalog**. Once defined, it joins the **Catalog**.
_Avoid_: User part, manual part

**Price**:
The cost of a single **Part**.
_Avoid_: Cost, MSRP, retail price

### Builds

**Build**:
A user's selection of **Parts**, holding at most one **Part** per **Part Category**.
_Avoid_: List, part list, rig, setup, configuration

**Build Total**:
The sum of the **Prices** of the **Parts** in a **Build**.
_Avoid_: Cost, subtotal, sum

**Compatibility Rule**:
A condition that determines whether two **Parts** can coexist in a **Build**.
_Avoid_: Check, validation, constraint

**Compatibility Conflict**:
A pair of **Parts** in a **Build** that violates a **Compatibility Rule**.
_Avoid_: Error, warning, issue
