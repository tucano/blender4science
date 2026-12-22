---
layout: default
title: Bacteriophage
parent: Blender Workflows
nav_order: 1
---

## Bacteriophage

Create and rig a low-poly model of a bacteriophage using the reference image below.

![Bacteriophage reference](../../assets/images/bacteriophage.png)

### Setup

- Blender 4.0
- A new Blender file

### Workflow

1. Delete the default cube with `X`.
2. Go to **Edit → Preferences → Add-ons** and enable the **Extra Objects** and **Curve Tools** add-ons for curves.

    ![Curve add-ons in Blender preferences](../../assets/images/Curve_and_Extra_tools-png.PNG)

3. Switch to the front orthographic view with `Numpad 1` or the [navigation gizmo](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/introduction.html#navigation-gizmo).

    ![Navigation gizmo](../../assets/images/navigation_gizmo.png)

4. Press `Shift+A`, choose **Image → Reference**, and load `bacteriophage.png`.
5. Press `G`, then `X`, to move the reference image to the left.
6. In the Outliner, right-click and create a collection named `Virus`.

    ![Blender interface](../../assets/images/Blender-Interface-1200.jpg)

7. Add an Archimedean spiral curve to model the sheath.

    ![Spiral settings for the sheath](../../assets/images/bacteriophage_spiral_parameters.png)

    | Parameter     | Value      |
    |:--------------|:-----------|
    | Turns         | 21         |
    | Steps         | 24         |
    | Radius Growth | 0.0        |
    | Radius        | 0.12       |
    | Height        | 0.06       |

8. In **Properties → Data → Geometry → Bevel**, set **Depth** to `0.035`.
9. Add a cylinder for the baseplate with 64 vertices, a radius of `0.2`, and a depth of `0.1`.
10. Press `Tab` to enter Edit Mode, then press `2` for Edge Select.
11. Select the top edge loop with `Alt+Left-click` and add the bottom loop with `Shift+Alt+Left-click`.
12. Press `Ctrl+B` to bevel the loops. Scroll to increase the number of segments.
13. In Object Mode, duplicate the baseplate with `Shift+D` to create the collar.
14. Press `G`, then `Z`, to move the collar up.

    ![Collar and sheath above the baseplate](../../assets/images/bacteriophage_body.png)

15. Press `Tab` to enter Edit Mode, then press `3` for Face Select.
16. Select the top face of the collar. Extrude it in place with `E`, scale it, then extrude again to form the neck.
17. With the top face of the neck selected, press `Shift+S`, then `2`, to move the 3D Cursor to the selection.
18. Press `Tab` to return to Object Mode.
19. Press `Shift+A` and add an icosphere for the head. Set **Subdivisions** to `1` and **Radius** to `0.5`.
20. Press `G`, then `Z`, to move the head up.

    ![Bacteriophage model with the head in place](../../assets/images/bacteriophage_body_and_head.png)

21. Select the collar and then add the head to the selection in the Outliner. Right-click and choose **Join**, or press `Ctrl+J` in the viewport.
22. Select the sheath and choose **Object → Convert → Mesh**. You can also find the command with `F3`.
23. In **Properties → Modifiers**, add a **Simple Deform** modifier to the sheath.
24. Choose **Bend** and set the angle to `0°`.
25. Try different bend angles and axes to see how the modifier changes the sheath.
26. Connect the head to the sheath so they bend together.
27. Select the sheath and press `Tab` to enter Edit Mode.
28. Select three vertices near the top of the coil, as shown below.

    ![Three vertices selected on the sheath](../../assets/images/three_top_vertex.png)

29. Add the head to the selection with `Ctrl+Left-click` in the Outliner.
30. Press `Ctrl+P` and confirm vertex parenting.
31. Adjust the bend angle and axis again. The head should follow the sheath.

    ![Head following the bend of the sheath](../../assets/images/bacteriophage_bending.png)

32. Press `Shift+S` to move the 3D Cursor to the world origin.
33. Press `Shift+A` to add an Empty at the origin and name it `BendPivot`.
34. Set the Empty as the **Origin** of the **Simple Deform** modifier to control the bend.
35. In the Outliner, click the eye icon to hide the `Virus` collection.
36. Switch to the front orthographic view to model a long tail fiber.
37. Press `Shift+A` and choose **Curve → Point**.
38. In Edit Mode, press `E` to add a point for the middle of the tail fiber. Press `E` again to add the tip.

    ![Control points for the tail fiber](../../assets/images/bacteriophage_leg.png)

39. Select the middle point.
40. Press `N` and use **Fillet/Chamfer** on the **Edit** tab.
41. In **Properties → Data → Geometry → Bevel**, set **Depth** to `0.035`.
42. Press `Tab` to return to Object Mode, then use `F3` to convert the tail fiber to a mesh.
43. In Edit Mode, select the edge loop at the tip with `Alt+Left-click` and press `F` to close it.
44. Press `3` for Face Select, extrude the new face, and left-click to confirm.
45. Press `S` and enter `0` to taper the tip to a point.
46. Return to Object Mode and make the `Virus` collection visible again.
47. Scale the tail fiber with `S`.
48. Select the tail fiber and press `M` to move it to the `Virus` collection.
49. In Object Mode, press `G`, then `X`, to position the tail fiber.
50. With the tail fiber selected, press `Shift+S` and choose **Cursor to Selected**.
51. Press `Shift+A` and add an armature.
52. Enter Edit Mode and use `G` to move the top of the bone to the middle of the tail fiber.
53. Extrude a second bone from that point to the tip of the tail fiber.

    ![Two bones inside the tail fiber](../../assets/images/bacteriophage_leg_bone.png)

54. Return to Object Mode.
55. Select the tail fiber.
56. Add the armature to the selection so that it is the active object.
57. Press `Ctrl+P` and choose **With Automatic Weights**.
58. In **Object Properties → Viewport Display**, set **Display As** to **Wire**.
59. Move the armature to the `Virus` collection.
60. Enter Pose Mode and test the rig by rotating the bones.
61. Return to Object Mode.
62. Select the sheath, then select `BendPivot` as the active object. Press `Ctrl+P` to parent the sheath.
63. Parent `BendPivot` to the baseplate. The hierarchy now looks like this.

    ```mermaid
    graph TD;
        Baseplate-->BendPivot-->Sheath-->Head;
    ```

64. Press `Shift+S` and return the 3D Cursor to the world origin.
65. In the `Virus` collection, add a spherical Empty with a radius of `0.5`. Name it `virus` and use it to control the whole model.
66. Select the baseplate, add the `virus` Empty as the active object, and press `Ctrl+P` to parent the baseplate to it.
67. The hierarchy now looks like this.

    ```mermaid
    graph TD;
        Virus-->Baseplate-->BendPivot-->Sheath-->Head;
    ```

68. Switch to the top view with `Numpad 7` or the navigation gizmo.
69. Parent the tail fiber’s armature to the baseplate.

    ```mermaid
    graph TD;
        Virus-->Baseplate-->BendPivot-->Sheath-->Head;
        Baseplate-->Armature-->TailFiber[Tail fiber];
    ```

    ![Object hierarchy in the Outliner](../../assets/images/virus_strcture.png)

70. In the 3D Viewport header, set **Transform Pivot Point** to **3D Cursor**.
71. Select the armature and the tail fiber. Duplicate them with `Shift+D` and rotate them by 45° with `R`, then `45`.

[Download the Blender file](https://github.com/tucano/blender4science/raw/main/course_material/Bacteriophage/bacteriophage.blend).
