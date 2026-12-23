# Offline Part Picker

A static, local-first PC part picker. A user assembles a **Build** from **Parts** in the **Catalog**, or defines a **Custom Part** when the **Catalog** doesn't have what they need.

## Language

### Parts

**Part**:
A single PC component that belongs to exactly one **Part Category** and carries a **Price** and a set of specs. A **Custom Part** is not a **Part**.
_Avoid_: Component, item, product

**Part Category**:
A classification of **Parts** by the role they play in a **Build**. There are nine: CPU, CPU Cooler, Motherboard, Memory, Storage, GPU, Case, Power Supply, Monitor.
_Avoid_: Type, slot, kind

**Catalog**:
The **Parts** available to a **Build**: those shipped with the app, plus any **Custom Parts** the user has defined.
_Avoid_: Inventory, library, database

**Custom Part**:
A name and a **Price** the user defines because the **Catalog** doesn't have what they need. A **Custom Part** has no **Part Category** and no specs, so it never participates in a **Compatibility Rule**. Once defined, it joins the **Catalog** and is available to every **Build**.
_Avoid_: User part, manual part

**Price**:
The cost of a single **Part** or **Custom Part**, stored as an integer number of cents.
_Avoid_: Cost, MSRP, retail price

### Builds

**Build**:
A user's selection of **Parts**, holding at most one **Part** per **Part Category**, plus any number of **Custom Parts**. A user may keep several **Builds**, each with a name.
_Avoid_: List, part list, rig, setup, configuration

**Build Total**:
The sum of the **Prices** of the **Parts** and **Custom Parts** in a **Build**.
_Avoid_: Cost, subtotal, sum

**Compatibility Rule**:
A condition that determines whether two **Parts** can coexist in a **Build**.
_Avoid_: Check, validation, constraint

**Compatibility Conflict**:
A pair of **Parts** in a **Build** that violates a **Compatibility Rule**. A **Build** may hold a **Compatibility Conflict**; the app warns rather than blocking.
_Avoid_: Error, warning, issue
