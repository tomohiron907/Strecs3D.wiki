# Quick Start Guide

This tutorial will guide you through the entire workflow: preparing the required 3D model and stress analysis files, and then using `Strecs3D` to generate a variable-density print file.

_⬅️ [Back to Home](Home)_

---

## 1. Required Files

You will need two files to work with `Strecs3D`:

1.  **STL file (`.stl`)**: The 3D geometry of the part you want to print.
2.  **VTU file (`.vtu`)**: The stress analysis result data from a Finite Element Method (FEM) analysis.

For this tutorial, we will use the following software to prepare the data:
-   **3D Modeling**: Autodesk Fusion
-   **Stress Analysis (FEM)**: FreeCAD

> **Note:**
> `Strecs3D` can also use `.vtu` files exported from Fusion's built-in FEM simulation workspace. However, there is a known bug in the macOS version of Fusion that may prevent successful export of the analysis results.

---

## 2. Data Prep Part 1: Creating the STL File (Fusion)

First, we'll create a simple cantilever beam model in Autodesk Fusion. For this example, a basic rectangular prism is sufficient.

![Screenshot of a rectangular prism model in Autodesk Fusion.](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3126722/b898be3b-eddd-43b5-b98f-67a6a8cd1aea.png)

Once your model is ready, export two types of files:

1.  **STEP File (`.step`)**
    This will be used for the stress analysis in FreeCAD.
2.  **Binary STL File (`.stl`)**
    This will be used directly in `Strecs3D`. STL files can be ASCII or binary format. **For `v1.0.0`, you must select the binary format.**

---

## 3. Data Prep Part 2: Stress Analysis (FreeCAD)

Next, we will perform a stress analysis using FreeCAD. If you are already familiar with FreeCAD's FEM workbench, you may skim this section. A great external resource for FreeCAD FEM can be found [here](https://cosmosdesign2021.com/fc019fem/).

> **Environment:** This tutorial uses **FreeCAD v1.0.0**. Your UI may look slightly different depending on your version and customization.

### Import STEP File and Save

1.  Create a new project in FreeCAD and import the **STEP file** you exported from Fusion.
2.  Save the FreeCAD project file.

### FEM Analysis Setup

1.  Switch to the **`FEM`** workbench from the workbench dropdown menu.
2.  Create an analysis container by clicking the **`A`** icon in the toolbar.

![Screenshot of the FEM workbench in FreeCAD with the 'A' icon highlighted.](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3126722/5373d909-0357-47c3-a436-e4a4bde3ab3d.png)

#### ① Assign Material
Click the "Assign material" icon (a sphere) and select **`PLA`** for this tutorial.

![Screenshot of the material selection dialog in FreeCAD with PLA selected.](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3126722/3475d6a7-b2a3-4434-ad56-d054bd80838c.png)

#### ② Set Boundary Conditions (Constraints and Loads)

**Constraint:**
1.  Click the "Create fixed constraint" icon.
2.  In the task panel, click `Add` and select the face you want to fix. We will fix one end face of the cantilever beam.

![Screenshot showing the fixed constraint being applied to the end face of the beam.](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3126722/ebab48b0-f48d-4e4e-81fa-760c1c8cad39.png)

**Load:**
1.  Click the "Create force constraint" icon.
2.  Click `Add` and select the face where the force will be applied.
3.  Set the direction of the force (downwards) and the magnitude (we will use `20 N`).

![Screenshot showing the force being applied to the top face of the beam.](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3126722/efb3052b-949a-4437-9edf-fffd86ae528e.png)

#### ③ Create Analysis Mesh

1.  In the Tree view, select the imported STEP model.
2.  Click a mesh creation icon. We will use `Gmsh` (the **`G`** icon).
3.  Set the mesh element size. A smaller size increases accuracy but also computation time. `Strecs3D` does not require a highly refined mesh, so a moderate size is sufficient.

![Screenshot of the Gmsh meshing dialog.](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3126722/24413c83-2366-454d-8742-9f192fe33a01.png)

#### ④ Run Analysis and Export Results

With the material, constraints, load, and mesh defined, you are ready to run the analysis.

1.  In the Tree view, find the `SolverCcxTools` object and select the **`Run solver calculations`** button (looks like a play icon).
2.  Wait a few moments for the calculation to complete.
3.  To view the results clearly, hide the original STEP model and the mesh object.
4.  In the Tree view, select the `Pipeline_CCX_Results` object. In the task panel, under `Coloring` -> `Field`, select **`von Mises Stress`** to visualize the stress distribution.

![Screenshot showing the calculated von Mises stress distribution on the beam.](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3126722/3fe5fc80-6141-419b-8674-10d689a2921d.png)
![A closer view of the stress results task panel in FreeCAD.](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3126722/3245408f-6031-4248-9ad1-74e112a5e924.png)

5.  After confirming the stress distribution is correct, export the result.
6.  With the `Pipeline_CCX_Results` object selected, go to `File` -> `Export`.
7.  Choose the file format **`FEM Result VTK (*.vtu)`** and save the file.

You now have the two required files: the **STL file** and the **VTU file**!

---

## 4. Using Strecs3D

Now it's time to use the `Strecs3D` application.

1.  Click `Open stl file` and import the **STL file** from Fusion.
2.  Click `Open vtu file` and import the **VTU file** from FreeCAD.

![Screenshot of Strecs3D with both STL and VTU files loaded.](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3126722/58b9224e-d419-44a4-a8f8-7b69d329b556.png)

### Region Partitioning and Infill Settings

1.  Click the **`Process`** button. The model will be partitioned into four regions based on the stress data. You can assign a different infill density to each region.
2.  Use the sliders on the right to adjust the preview of each region (toggle visibility, change opacity).
3.  Use the sliders on the left to adjust the **stress thresholds** that define the boundaries between regions. This allows you to define rules like "for the stress range XX MPa to YY MPa, set the infill density to ZZ%."

For this example, we set the infill densities from the lowest-stress region to the highest as **8%, 20%, 30%, and 50%**.

![Screenshot of Strecs3D after processing, showing the partitioned model and the infill density sliders.](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3126722/b47b331c-775e-4e78-bcba-c6ffa0266de3.png)

### Exporting the 3mf File

> **Supported Slicers:**
> Currently, `Strecs3D` supports **Ultimaker Cura** and **Bambu Studio**. Support for more slicers is planned for future updates.

Once you are satisfied with the settings, click the `Export` button to save a **`.3mf`** file. This file format contains not only the model geometry but also the infill density information for each region.

---

## 5. Slicing and Final Checks (Bambu Studio)

Open the `.3mf` file you just exported in Bambu Studio. When you slice the model, the slicer will automatically generate the infill pattern according to the densities you set in `Strecs3D`.

![Screenshot of the sliced model in Bambu Studio, showing the variable gyroid infill.](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3126722/6c11ff9b-a683-4195-b7b7-6e20c89dc22b.png)

> **Tip for Previewing:**
> To better visualize the infill in the slicer preview, you can temporarily set:
> -   **Top solid layers**: 0
> -   **Bottom solid layers**: 0
> -   **Infill pattern**: Gyroid

### Fine-Tuning Infill in the Slicer

You can make minor adjustments to the infill densities directly in the slicer. In Bambu Studio, go to the `Object` tab. You will see the different parts (regions) that `Strecs3D` created, where you can modify their infill densities individually.

![Screenshot of the Objects list in Bambu Studio, showing the partitioned parts ready for individual settings.](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3126722/f7ee0cee-62c4-47ad-b6c7-88ea0dd89b0a.png)

From here, you can proceed with 3D printing as you normally would.

---

## 6. Finished!

Here is the final printed part! As designed, the areas subjected to higher stress have a denser infill structure.

![Photo of the final 3D printed cantilever beam, showing the dense infill near the fixed end.](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3126722/1bfc1874-26e1-4607-89df-edcbb7c4ab38.jpeg)

---

## Summary

This guide explained how to use `Strecs3D` with Fusion, FreeCAD, and Bambu Studio. However, any software that can handle the **STL, VTU, and 3mf** file formats can be used to achieve a similar workflow. (Note: v1.0.0 may not be fully compatible with all software; compatibility will be improved in future updates.)

For bug reports or feature requests, please open an issue on the **[Strecs3D GitHub repository](https://github.com/tomohiron907/Strecs3D/issues)** or contact the developer on X (formerly Twitter).

We'd love to see what you create! Please share your work with the hashtag **[#Strecs3D](https://x.com/hashtag/Strecs3D?src=hashtag_click)**.

---
_⬅️ [Back to Home](Home)_