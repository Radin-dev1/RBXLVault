# Copperback with a real stud texture

[Six styles](../../Styles.md) · [Stud preset](../../Style-Presets.json) · [Claude prompt](../../Claude-Prompt.md)

[![Copperback in teal armor with a square stud pattern](../styles/stud.png)](../styles/stud.png)

**One image covers 44 parts.** Zoom in on the crown, shoulder guards and feet. The same square stud has a bright upper edge and a dark lower edge on every panel. The four tinted Blender materials share the original image. The amber plates, eyes, horns, teeth, claws and gems keep their clean edges.

## Six views

Open a view at full size to check the pattern. Each image is 1024 × 1024 and spans 10 studs. Copperback is eight studs long.

| [Front](front.png) | [Back](back.png) | [Left camera](left.png) |
| --- | --- | --- |
| ![Front with clean eyes and muzzle](front.png) | ![Rear armor and tail](back.png) | ![Plain flank and studded shoulder](left.png) |
| **[Right camera](right.png)** | **[Top](top.png)** | **[Bottom](bottom.png)** |
| ![Studded panels around a single gold diamond](right.png) | ![Crown and six dorsal plates](top.png) | ![Foot pads and belly](bottom.png) |

## Rebuild the material

1. Load the original **stud.webp** once. The image is 894 × 894 pixels with a 4 × 4 grid of studs and an alpha channel. Use sRGB color, straight alpha, linear interpolation and Repeat. The rendered example pictures are comparison targets. Supply the source tile through the texture slot.
2. Set the distance between stud centers to **0.36 studs**. One full image covers **1.44 × 1.44 studs** because each row contains four studs. For another image, multiply its column and row counts by the requested spacing. Check the grid before applying these defaults.
3. Project the broad flat faces into a UV map named `StudUV`. Divide face-local distances by the full image repeat size. Offset the UVs to center complete rows. Leave the narrow bevels in the base material. A 2.88 × 1.44 stud test panel should show eight columns and four rows.
4. Use the image alpha as the blend factor. For this example, multiply the image color by the panel color and a gain of 2.6 in linear space. Blend that over the original panel color and connect the result to Base Color. Keep material opacity at 1. This preserves the armor tint and the painted light and shadow on each stud.
5. Pack the source image into the Blender file. If the target export loses the tinted overlay, bake the final color to a separate opaque atlas on the export copy. Inspect both the shoulder and foot after import.

## Verified in Blender

The saved model reopened with the original image packed and no adjacent texture file. The packed bytes matched the source. The UV spacing check passed on 976 face edges across 44 parts. A fresh render matched the preview within one 8-bit color step per channel. These checks cover the Blender example. Buildwind integration and Roblox Studio import still need testing.

Keep these views separate from the [original geometry test](../copperback/README.md). Its expected image hashes apply only to that set.
