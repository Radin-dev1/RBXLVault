# Copperback in Stud style

[All styles](../../Styles.md) · [Stud preset](../../Style-Presets.json) · [Claude prompt](../../Claude-Prompt.md)

[![Copperback with square studs across its face, horns, plates, chest and claws](../styles/stud.png)](../styles/stud.png)

**All 148 parts and all 4,436 faces use the same stud image.** Zoom in on the eye highlights, front teeth, horn tips and claws. Turn the model over to see the same treatment on its belly and foot pads. Each of the 19 materials keeps its own color.

## Six views

Each image is 1024 × 1024 and spans 10 studs. Copperback is eight studs long.

| [Front](front.png) | [Back](back.png) | [Left camera](left.png) |
| --- | --- | --- |
| ![Studs across the eyes, muzzle and teeth](front.png) | ![Textured rear armor and tail](back.png) | ![Studs on the flank and feet](left.png) |
| **[Right camera](right.png)** | **[Top](top.png)** | **[Bottom](bottom.png)** |
| ![Textured gold flank diamond](right.png) | ![Crown and six textured amber plates](top.png) | ![Studs on foot pads and belly](bottom.png) |

## How to recreate the finish in Blender

1. Load **stud.webp** once and pack it into the Blender file. The source is 894 × 894 pixels with a 4 × 4 grid and an alpha channel. Use sRGB, straight alpha, linear interpolation and Repeat. Supply the original image through the texture slot.
2. Use a base spacing of **0.36 studs** between centers. The full image repeats every **1.44 studs** on each axis. On this model, 100 parts use the base spacing and 48 small parts use a tighter spacing. The smallest spacing is 0.065 studs. Keep the image square when adjusting either axis.
3. Include every mesh face. In this example the bevels are part of the editable mesh. Project each polygon onto its local plane and store the coordinates in `StudUV`. Divide local distances by the full repeat size and center the rows. Check the small triangular faces and the underside.
4. Use the image alpha to blend the tinted stud detail over the opaque base. Multiply the image color by the part color with a gain of 2.6 on darker materials or 2.1 on bright materials. On very dark parts, lift the highlight tint slightly. Carry the result into emission where a material already emits light.
5. Apply the same image to new parts automatically. After each change, verify that every evaluated face has usable UVs and a material connected to the stud image. List any missed part and repeat the check after repair.
6. If an export loses the tinted overlay, bake an opaque color atlas on a separate export copy. Inspect the eye, claw, foot pad and large armor panel after import.

## Verified in Blender 5.2 LTS

| Check | Result |
| --- | --- |
| Mesh coverage | 148 of 148 parts |
| Face coverage | 4,436 of 4,436 faces with nonzero UV area |
| Texture source | All 19 materials use the same packed image. Its bytes matched the original. |
| Scale | 16,552 face edges checked against the projected lengths at each part's spacing |
| Reopen test | With no separate texture file, the 680 × 570 preview rendered identically. |

The checks cover this Blender file. Buildwind integration and Roblox Studio import still need testing. The [original six-view geometry test](../copperback/README.md) has its own images and expected hashes.
