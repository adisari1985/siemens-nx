<h1 align="center">Siemens Nx - Integrated CAD CAM CAE Platform on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-44cc11?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Siemens Nx - CAD software, CAM machining, CAE simulation, parametric modeling, Windows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Siemens Nx on Windows, reference page banner" width="100%"></p>

<h2 align="center">Open the Setup Guide</h2>

<p align="center">
  <a href="https://adisari1985.github.io/siemens-nx/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Siemens Nx

Siemens Nx is an integrated product engineering suite from Siemens Digital Industries Software that combines computer-aided design, manufacturing, and engineering analysis. Engineers use it to model parts and assemblies, program CNC toolpaths, and run structural simulations within a single Windows application.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or later) |
| CPU | Intel Core i5 / AMD Ryzen 5, 4 cores | Intel Core i7 / AMD Ryzen 7, 8 cores |
| RAM | 16 GB | 32 GB or more |
| GPU | Direct3D 11 certified workstation card, 4 GB VRAM | NVIDIA Quadro / AMD Radeon Pro, 8 GB VRAM |
| Storage | 50 GB SSD free space | 200 GB NVMe SSD |
| License | Active Siemens licensing (node-locked or floating) | Floating license server with Teamcenter integration |

## Recipes

### Recipe 1: Create a parametric sketch and extrude it into a solid

Turn a 2D profile into a constrained 3D body ready for downstream features.

1. Open a new part and choose **Sketch** from the Home ribbon, picking the XY plane as the support.
2. Draw a closed profile with **Profile** or **Rectangle**, then apply **Rapid Dimension** and geometric constraints until the sketch shows fully constrained.
3. Click **Finish Sketch**, then select **Extrude** and pick the sketch curve.
4. Set the start and end distances in the Extrude dialog and confirm with **OK**.

**Gotcha:** An under-constrained sketch will still extrude, but later parameter edits can move geometry unpredictably, so close all degrees of freedom first.

### Recipe 2: Build an assembly from existing part files

Place multiple components into a single assembly and constrain them into position.

1. Create a new assembly file with **File > New > Assembly**.
2. Use **Add Component** and browse to your part files, placing each one at the origin.
3. Apply **Assembly Constraints** such as **Touch Align**, **Concentric**, or **Distance** between mating faces.
4. Check the constraint status in the Assembly Navigator until no components show as under-constrained.

**Gotcha:** Loading parts from a network drive without the assembly load options set to the correct search directories leads to unresolved components on reopen.

### Recipe 3: Generate a CNC roughing toolpath for a pocket

Program a cavity milling operation on a machined part and verify the cut.

1. Switch to the **Manufacturing** application and define the part and blank in the **Geometry View**.
2. Create a mill operation with **Create Tool** and pick an end mill from the tool library.
3. Choose **Cavity Mill** and select the pocket floor and walls as the cut region.
4. Set stepover, cut depth, and feed rates, then click **Generate**.
5. Run **3D Dynamic Verify** to confirm the toolpath clears material without gouges.

**Gotcha:** A cut region that includes the top face will produce a toolpath that plunges through the part, so limit the region to the pocket only.

### Recipe 4: Run a linear static stress analysis on a bracket

Apply loads and constraints to a part and solve for displacement and stress.

1. Open the part and start the **Advanced Simulation** application.
2. Create a FEM with a mesh size and run **3D Tetrahedral Mesh**.
3. Apply **Fixed Constraint** to the mounting holes and a **Force** or **Pressure** load to the loaded face.
4. Create a **Solution**, solve it, and inspect results with the **Post Processing** contour plot.

**Gotcha:** Solving with the default coarse mesh can miss stress concentrations at fillets, so refine the mesh locally before trusting peak values.

### Recipe 5: Check interference between assembly components

Detect clashes before release by running a clearance analysis across the assembly.

1. Open the assembly and choose **Analysis > Interference** from the assembly toolbar.
2. Select the components to test, or choose the entire assembly.
3. Enable **Interference Check** and set the tolerance for touching faces.
4. Review the listed clashes and use **Zoom to Interference** to jump to each problem area.
​
**Gotcha:** Interference detection ignores assembly constraints, so mated faces set to touch may report as zero-volume overlaps unless the tolerance is raised slightly.

### Recipe 6: Export a model to STEP for a supplier

Produce a neutral CAD file that downstream systems can open without native Nx data.

1. Open the part or assembly and choose **File > Export > STEP214**.
2. Select the bodies to export and set the output directory.
3. In the STEP dialog, choose the AP214 schema and enable **Export Assembly** if needed.
4. Click **OK** and open the log window to confirm the export completed without errors.

**Gotcha:** Exporting an assembly without the component search paths resolved drops missing parts silently, so confirm every component appears in the STEP file before sending.
​
## FAQ

### How do I switch between the Design and Manufacturing applications in Nx?

Use the **Application** tab or the Start menu inside the ribbon to change roles, which loads the relevant toolbars for modeling, CAM, or simulation without closing the part.

### What file format does Nx use for native parts and assemblies?

Native files use the `.prt` extension for both parts and assemblies. The assembly structure is stored in the part file plus the load options that point to component locations.

### Why does my Nx part open with missing constraints or suppressed features?

This usually means the part was created in a newer Nx release or with a feature set your license does not include. Check the **Part Navigator** for suppressed or out-of-date features and review the load log.

### Can I run Nx CAM posts for a specific machine controller?

Yes. Post processors are configured in the **Post Processing** dialog under Manufacturing, where you select a `.tcl` post and the machine definition that matches your controller.

## Notes

Siemens Nx is a commercial product of Siemens Digital Industries Software. Windows is a trademark of Microsoft Corporation. Feature names, dialogs, and file formats referenced here follow the current Nx documentation and may differ across releases.

<!-- m:00b4697d15 -->

