---
layout: default
title: Load a PDB file
parent: Atomic Blender
nav_order: 1
---

## Load a PDB file

### Setup

- Blender 4.0
- A new Blender file

### Workflow

1. Delete the default cube with `X`.
2. Go to **Edit → Preferences → Add-ons**, enable Atomic Blender, and select **Utility Panel**.

    ![Utility Panel checkbox in the Atomic Blender add-on settings](../../assets/images/AtomicBlender_Panel.png)

3. Choose **File → Import → PDB (.pdb)**.
4. Import [morphine.pdb](https://raw.githubusercontent.com/tucano/blender4science/main/course_material/Atomic_Blender/01_load_pdb/morphine.pdb).
5. Expand the `morphine.pdb` collection in the Outliner. The atoms are grouped by element.
6. Press `N` to open the sidebar. On the **Create** tab, open **Atomic Blender Utilities**.
7. Enter the element name, such as Carbon, and specify the radius in picometers (pm).

    ![Radius controls in Atomic Blender Utilities](../../assets/images/AtomicBlender_Utils.png)

8. Set the radius of carbon, oxygen, and nitrogen to 40 pm.
9. Switch to **Material Preview** using the shading controls in the upper-right corner of the 3D Viewport.
10. To give the atoms a polished finish, set **Metallic** and **Roughness** to 0.25.
11. Press `Shift+A` and add a plane to use as a backdrop.
12. Select the plane, then add the camera to the selection so that the camera is the active object.
13. Press `N` and open the **Item** tab. Right-click the camera’s Z rotation and choose **Copy Single to Selected** to align the plane with the camera.
14. With the plane selected, enter Edit Mode and switch to Edge Select. Select the far edge and press `E`, then `Z`, to extrude it along the Z axis.
15. Select the middle edge.
16. Press `Ctrl+B` to bevel the edge. Move the pointer to set the width and scroll to increase the number of segments.
17. In Object Mode, select the plane and choose **Object → Shade Smooth**.
18. Render the molecule.

[Download the Blender file](https://github.com/tucano/blender4science/raw/main/course_material/Atomic_Blender/01_load_pdb/01_load_pdb.blend).
