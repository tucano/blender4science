---
layout: default
title: Fix a PDB Model
parent: Atomic Blender
nav_order: 2
---

## Fix a PDB model

### Setup

- Blender 4.0
- A new Blender file

### PDB molecule

The ciprofloxacin model comes from an [SDF file on Mol-Instincts](https://www.molinstincts.com/sdf-mol-file/ciprofloxacin-sdf-CT1000048109.html). It was converted to PDB with the [UNM 3D structure converter](https://datascience.unm.edu/tomcat/biocomp/convert). If the converter returns a division-by-zero error, try a different converter.

### Workflow

1. Delete the default cube with `X`.
2. Import [ciprofloxacin.pdb](https://raw.githubusercontent.com/tucano/blender4science/main/course_material/Atomic_Blender/02_fix_pdb/ciprofloxacin.pdb).
3. Use the following import settings.

    | Parameter     | Value      |
    |:--------------|:-----------|
    | Balls type    | Mesh       |
    | Balls radius  | 0.5        |
    | Stick type    | Duplivert  |
    | Bonds         | Active     |
    | Bond radius   | 0.1        |

4. Use the Outliner to organize the atoms and bonds before joining them into a single mesh.
5. Hide the hydrogen atoms. You’ll see that the ends of the sticks are capped.
6. Delete the cap object (`Hydrogen_sticks_cup`).
7. Remove the caps from the other sticks too. These extra faces can interfere with shading.
8. Select the `Carbon_Stick_mesh` instances, press `Ctrl+A`, and choose **Make Instances Real**.
9. Select the stick segments with one segment active, then press `Ctrl+J` to join them.
10. Press `Tab` to enter Edit Mode, select the vertices, then press `M` and choose **By Distance** to merge overlapping vertices.
11. Return to Object Mode and repeat these steps for each type of stick.
12. Select all the stick objects in the Outliner, press `Ctrl+J`, and name the resulting mesh `sticks`.
13. In the Outliner, create a collection named `Molecule` under **Scene Collection**.
14. Move `sticks` to the `Molecule` collection.
15. Repeat the cleanup for each type of atom.
    - Press `Ctrl+A` and choose **Make Instances Real**.
    - Select the atoms of the same type with one atom active.
    - Press `Ctrl+J` to join them.
    - Enter Edit Mode with `Tab`, select the vertices, then press `M` and choose **By Distance**.
16. In Object Mode, select the atom meshes and press `Ctrl+J` to join them.
17. Name the resulting mesh `balls` and move it to the `Molecule` collection.
18. Select `balls` and open **Material Properties**. Rename the materials by element, using names such as `Carbon.Atoms`.
19. Select `sticks` and create separate materials for the bonds, using names such as `Carbon.Bonds`.
20. Select `sticks` and `balls`, then press `Ctrl+J` to join them.
21. Name the final mesh `Ciprofloxacin`.
22. To try a simple deformation, add a **Wave** modifier.
23. Play the animation to see the effect on the molecule.
24. To animate the molecule’s rotation, follow these steps.
    - Remove the **Wave** modifier.
    - Press `N` to open the sidebar and select the **Item** tab.
    - Hover over **Rotation** and press `I` to insert a keyframe.
    - At frame 100, set **Z Rotation** to `360°` and insert another rotation keyframe.
    - At frame 120, set **Z Rotation** to `720°` and insert the final rotation keyframe.
25. Render the animation with Eevee.

[Download the completed Blender file](https://github.com/tucano/blender4science/raw/main/course_material/Atomic_Blender/02_fix_pdb/02_fix_pdb_complete.blend).
