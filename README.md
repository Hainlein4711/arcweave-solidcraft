# ArcWeave — SolidCraft Command Plugin (`arcweave`)

Official single-ZIP release mirror for the **ArcWeave** SolidCraft command plugin (`craft:plugin@0.2.0`), enabling **1-click installation via `Install from URL…`** and automatic in-app updates (`updates.github`) in SolidCraft.

- **Full source code, CLI, Browser Studio, examples & issue tracker:** https://github.com/Hainlein4711/ArcWeave
- **Companion exporter plugin (`arcweave-export`):** https://github.com/Hainlein4711/arcweave-export-solidcraft

## Install in SolidCraft

1. Open **Preferences › Plugins › Install from URL…** in SolidCraft.
2. Paste:
   ```text
   Hainlein4711/arcweave-solidcraft
   ```
   *(or `https://github.com/Hainlein4711/arcweave-solidcraft`)*
3. Review the requested permissions and click **Install**.
4. Repeat with **`Hainlein4711/arcweave-export-solidcraft`** to add direct `.gcode` / `.gcode3mf` / `.awstl` / `.awglb` export.

## What This Plugin Adds

- `arcweave.configure` — Configure non-planar toolpaths (`nonplanar-vase`, `strand-wall`, `hybrid-vessel`, `strand-calib`), derive bounding dimensions (`inspect.measure`) or read named sketch outlines (`sketch.inspect`), and store the spec in `.sc` designs (`storage@0.1`).
- `arcweave.diagnostics` — Read-only preflight collision, volumetric flow, layer-time, and overhang checks.
- `arcweave.save-machine-profile` — Persist custom `MachineProfile` JSONs in SolidCraft user storage (`user-storage@0.1`).

> [!WARNING]
> Non-planar and free-strand toolpaths move X, Y, and Z simultaneously. Always verify generated G-code in a previewer, adapt your `MachineProfile` / print-head collision envelope, and supervise initial runs. Provided **"AS IS"** without warranty (`MIT OR Apache-2.0`).
