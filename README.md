# ArcWeave — SolidCraft Command Plugin (`arcweave`)

Official SolidCraft Workshop & single-ZIP release mirror for the **ArcWeave** command plugin (`craft:plugin@0.2.0`), enabling **1-click installation via SolidCraft Workshop or `Install from URL…`** and automatic in-app updates (`updates.github`).

![ArcWeave Non-Planar Wave Vase](images/demo-wave-vase.png)

> [!IMPORTANT]
> **Two-plugin setup:** This plugin (`ArcWeave`) handles configuration, preflight diagnostics, and 3D viewport preview. To export `.gcode` / `.gcode.3mf` / `.awstl` / `.awglb`, also install the companion **[ArcWeave Exporter](https://workshop.solidcraft.io/plugin/hainlein/arcweave-export)** ([GitHub](https://github.com/Hainlein4711/arcweave-export-solidcraft)).

- **SolidCraft Workshop:** https://workshop.solidcraft.io/plugin/hainlein/arcweave
- **Companion exporter plugin (`arcweave-export`):** [Workshop](https://workshop.solidcraft.io/plugin/hainlein/arcweave-export) · [GitHub](https://github.com/Hainlein4711/arcweave-export-solidcraft)
- **Full source code, CLI, Browser Studio, examples & issue tracker:** https://github.com/Hainlein4711/ArcWeave
- **License:** Dual-licensed under **MIT OR Apache-2.0** (see [`LICENSE-MIT`](LICENSE-MIT) and [`LICENSE-APACHE`](LICENSE-APACHE)).

**Requires SolidCraft 0.50.0 or newer.** If the install fails, update SolidCraft first.

## Install in SolidCraft

1. **Recommended:** Open **[ArcWeave on SolidCraft Workshop](https://workshop.solidcraft.io/plugin/hainlein/arcweave)** (and **[ArcWeave Exporter](https://workshop.solidcraft.io/plugin/hainlein/arcweave-export)**) and click **Open in SolidCraft**.
2. Or open **Preferences › Plugins › Install from URL…** and paste:
   ```text
   Hainlein4711/arcweave-solidcraft
   ```
   *(or `https://github.com/Hainlein4711/arcweave-solidcraft`)*
3. Review the requested permissions and click **Install**, then install **`Hainlein4711/arcweave-export-solidcraft`** as well.

## What This Plugin Adds

- `arcweave.configure` — Choose a generator and store its settings in the design: `mesh-nonplanar-top` (any closed body, curved top layers with `lines` or `concentric` top skin), `mesh-vase` (spiral that follows a body), `nonplanar-dome` (true 3D curved dome/bowl/lamp-shade shells), and the parametric `nonplanar-vase`, `strand-wall`, `hybrid-vessel`, `strand-calib`.
- `arcweave.diagnostics` — Read-only checks: print-head collision, volumetric flow, layer time, overhangs.
- `arcweave.preview` *(release after 0.2.0)* — Draws the toolpath into the design as a coloured 3D sketch, so you can look at it before exporting.
- `arcweave.save-machine-profile` — Store your own `MachineProfile` JSON in SolidCraft user storage.

## Quick start

1. Install this plugin and **`Hainlein4711/arcweave-export-solidcraft`**.
2. Model or open a closed body. Run **ArcWeave › `configure`**, pick **Mesh Non-Planar Top**, enter the body's name (e.g. `Body1`) and your machine profile.
3. Run **ArcWeave › `diagnostics`** and fix what it reports.
4. Run **ArcWeave › `preview`** and hide the body to see the toolpath:

   ![Whole toolpath of a domed part: orange base, blue walls, grey infill, pink curved top](images/preview-whole-part.png)

   Large parts show every n-th layer; layers with curved paths are kept first. **From Height** / **To Height** show one range in full:

   ![Only the layers above 20 mm: curved top in pink, planar rim at the steep edges in blue](images/preview-curved-top.png)

5. Export with **ArcWeave Non-Planar 3MF** or **ArcWeave Non-Planar G-code** and check the G-code in a viewer before printing.

Full quick start: [SOLIDCRAFT-QUICKSTART.md](https://github.com/Hainlein4711/ArcWeave/blob/main/docs/SOLIDCRAFT-QUICKSTART.md)

> [!NOTE]
> Not yet tested on a printer. With the generic Klipper profile only top surfaces up to about 10–12° are printed curved; steeper areas stay planar.

![ArcWeave Free-Strand Lattice Wall](images/demo-strand-wall.png)

![ArcWeave Non-Planar Dome](images/demo-nonplanar-dome.png)

> [!WARNING]
> Non-planar and free-strand toolpaths move X, Y, and Z simultaneously. Always verify generated G-code in a previewer, adapt your `MachineProfile` / print-head collision envelope, and supervise initial runs. Provided **"AS IS"** without warranty (`MIT OR Apache-2.0`).

## In SolidCraft

![ArcWeave in SolidCraft](images/in-app.png)

### Live Diagnostics Panel

![ArcWeave Live Diagnostics Panel in SolidCraft](images/live-panel.png)

## Works well with

- **[ArcWeave Exporter](https://workshop.solidcraft.io/plugin/hainlein/arcweave-export)** — Export configured non-planar toolpaths as G-code, `.gcode.3mf`, strand STL, or flow-heatmap GLB.
- **[FDM Toolkit](https://workshop.solidcraft.io/plugin/hainlein/fdm-toolkit)** — Prepare CAD bodies with printable edges and orientation checks before generating non-planar paths.

## Feedback & Questions

Have you tried ArcWeave on a part or slicer? Leave a comment on the [Workshop page](https://workshop.solidcraft.io/plugin/hainlein/arcweave) or open an issue on [Hainlein4711/ArcWeave](https://github.com/Hainlein4711/ArcWeave/issues). Every comment is read and answered.


## Support

[![Ko-fi](https://img.shields.io/badge/Ko--fi-support-FF5E5B.svg?logo=ko-fi&logoColor=white)](https://ko-fi.com/hainlein) [![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00.svg?logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/spookyger0)

ArcWeave is free and open-source (`MIT OR Apache-2.0`). If it saves you time or helps with your projects, you can optionally support its development on [Ko-fi](https://ko-fi.com/hainlein) or [Buy Me a Coffee](https://www.buymeacoffee.com/spookyger0).
