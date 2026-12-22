---
layout: default
title: Molecule Shading
parent: Atomic Blender
nav_order: 3
---

## Shade a DNA molecule

### Setup

- Blender 4.0
- A new Blender file

### Workflow

1. Delete the default cube with `X`.
2. Import [dna.pdb](https://raw.githubusercontent.com/tucano/blender4science/main/course_material/Atomic_Blender/03_DNA_pdb/dna.pdb).
3. Use the import settings shown below.

    ![Import settings for the DNA PDB file](../../assets/images/DNA_Import.png)

4. In the Outliner, hide everything except the oxygen atoms.
5. Add a **Subdivision Surface** modifier to the `Oxygen_ball` mesh to smooth the sphere.
6. Use a Noise Texture to vary the color of the matte surface.
7. Select `Oxygen_ball` and open **Material Properties** to find the `Oxygen` material.
8. Switch to the **Shading** workspace to edit the material nodes.
9. Set **Base Color** to the hex value `344EFF`.
10. Set **Roughness** to `1.0` and **Metallic** to `0.0`.
11. Press `Shift+A` to add a **Noise Texture** node.
12. Use a Color Ramp to restrict the noise to a specific range of colors.
13. Press `Shift+A` to add a **Color Ramp** node. Connect the Noise Texture’s **Fac** output to the ramp’s **Fac** input and the ramp’s **Color** output to **Base Color**.
14. Apply this material to the other atom meshes.
15. Select the light and delete it with `X`.
16. In **World Properties**, enable **Use Nodes** for the world surface.
17. In the Shader Editor, switch from **Object** to **World**.
18. Press `Shift+A` to add a **Sky Texture**. Use **Hosek/Wilkie** for Eevee and set **Ground Albedo** to `0.35`.
19. Zoom the viewport out from the molecule.
20. Select the camera and press `Ctrl+Alt+Numpad 0` to align it to the current view.
21. Set the camera’s **Clip End** to 2,000 meters.
22. Insert a keyframe for the camera’s location.
23. Go to frame 100.
24. Press `G`, then `Z` twice, to move the camera forward along its local Z axis.
25. Insert a second location keyframe.

[Download the Blender file](https://github.com/tucano/blender4science/raw/main/course_material/Atomic_Blender/03_DNA_pdb/dna.blend).
