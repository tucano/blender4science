---
layout: default
title: DNA in MolecularNodes
parent: Molecular Nodes
nav_order: 1
---

## DNA in Molecular Nodes

### Setup

- Blender 4.0
- A new Blender file
- The Molecular Nodes add-on

### Workflow

1. Delete the default cube with `X`.
2. Press `Numpad 7` to switch to the top orthographic view.
3. Press `Shift+A` and add a Bézier curve.
4. Press `Tab` to enter Edit Mode.
5. Press `E` to extend the curve with additional control points.
6. Return to Object Mode.
7. With the Bézier curve selected, open the [Geometry Nodes workspace](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/index.html).
8. Click **New** in the Geometry Nodes editor.
9. Press `Shift+A` and add a **DNA Double Helix** node.
10. To preview the helix, connect **Helix Curve** to the **Geometry** input of **Group Output**.
11. Press `Shift+A` and add a **DNA Bases** node. A new collection named `prim_DNA` appears in the Outliner.
12. To display the bases as spheres, add a **DNA Style Spheres Eevee** node. Use the screenshot as a guide for the connections.

    ![Geometry Nodes setup for a DNA double helix](../../assets/images/DNA_MolecularNodes.png)

13. Edit the Bézier curve to reduce the number of control points.
14. To animate the helix unwinding, go to frame 1 in the timeline and insert keyframes for `unwind` and `zip`, both set to `1.0`.
15. At frame 100, set `unwind` to `0.0` and `zip` to `2.5`, then insert another keyframe for each parameter.
16. Play the animation to see the stylized unwinding effect.

[Download the Blender file](https://github.com/tucano/blender4science/raw/main/course_material/MolecularNodes/DNA_MolecularNodes.blend).
