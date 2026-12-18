# Copperback · Six-view reconstruction test

[Claude prompt](../../Claude-Prompt.md) · [Workflow](../../Workflow.md) · [Expected measurements](expected.json)

Can Buildwind rebuild one creature, keep its markings on the correct side and edit just one plate? These images come from a single original Blender scene built for this test. They illustrate the target output. The Buildwind feature still needs to be implemented and tested.

For the version with an actual tiled stud image, open [Copperback in Stud style](../stud/README.md). The measurements and image hashes below belong to the original test.

## Six inputs

Use these six transparent PNGs as the approved design. Each image is 1024 × 1024. Open any view at full size to inspect a detail.

| [Front](front.png) | [Back](back.png) | [Left camera](left.png) |
| --- | --- | --- |
| ![Front with chipped horn on screen right](front.png) | ![Back with chipped horn on screen left](back.png) | ![Left camera looking at the plain flank](left.png) |
| **[Right camera](right.png)** | **[Top](top.png)** | **[Bottom](bottom.png)** |
| ![Right camera showing one gold flank diamond](right.png) | ![Top showing six gold plates down the spine](top.png) | ![Bottom showing four feet and belly](bottom.png) |

**Reconstruction request**

> Rebuild this creature as editable parts. The nose-to-tail length is 8 studs. Match the six pictures, name each plate from neck to tail and preserve one-sided details. Show any uncertain attachments before finalizing. Use these pictures for shape. For Stud style, cover every part as shown in the [textured version](../stud/README.md).

## What to check

1. **Scale.** The camera covers 10 studs. One stud spans 102.4 pixels. Use the same scale for all six images, including the narrower front view. The nose-to-tail span is 819.2 pixels before rounding to occupied pixels.
2. **Side.** The creature faces −Y. Its own left is +X. The chipped horn appears on screen right from the front and screen left from the rear. The camera at +X sees the single gold flank diamond. The camera at −X sees a plain flank.
3. **Count.** Follow the six amber plates from the neck to the tail in the top view. The smallest one sits lower on the tail. The gold band across the tail tip and the forehead gem are separate details. In the rear view several plates overlap.
4. **Underside.** Locate four foot pads, three claws per foot and a pale segmented belly. A visible dark pad is a filled surface. Do not cut a hole through the foot.
5. **Edit.** Reduce the height of `plate_06` by 50% about its base. Its base stays attached at Y = 2.71 studs. Check that the other five parts retain their transforms and mesh data. Undo and compare with the original state.

### Measurements from the supplied images

| Pair | Occupied area in pixels, width × height | Silhouette overlap after horizontal flip |
| --- | ---: | ---: |
| Front and back | 442 × 530 | 99.95% |
| Left and right | 820 × 530 | 99.96% |
| Top and bottom | 442 × 820 | 99.97% |

These are calibration measurements for the **input images**. For each PNG, count pixels with alpha ≥ 128 as foreground. Measure the tight bounding rectangle. Flip the second mask horizontally, then divide the shared area by the union. A perfect outline can still hide a misplaced diamond or a missing interior plate.

[expected.json](expected.json) records the cameras, image hashes, measurements and feature checks. Its top-view plate intervals are ordered from neck to tail. To reproduce them on this file, scan column 512 over rows 180–650 for opaque pixels whose red channel exceeds blue by more than 35. Use zero-based coordinates with the ending row excluded. That color test applies only to these reference pixels.

## Three ways to test Buildwind

| Test | Inputs | Evidence of success |
| --- | --- | --- |
| Generate | Use the text request in the [Claude prompt](../../Claude-Prompt.md) with no Copperback images. | Six consistent views and the requested features. Allow original designs. Pixel matching does not apply. |
| Rebuild | Use only the six images above and the 8-stud length. | Compare the rendered result with each input. Check part IDs and the extra angle below. Keep the answer file out of model inputs. |
| Catch mistakes | Swap the two side labels in a test copy, hide one plate in the candidate or retry a locked view. Test each separately. | Detect the wrong-side diamond even if the outline passes. Report the missing plate. Keep the locked view unchanged. |

<details>
<summary>Open the seventh angle after reconstruction</summary>

![Independent three-quarter reference showing the chipped horn, the diamond and the staggered armor](preview.png)

Look from the front and the creature's left, with the camera above eye level. The camera offset is proportional to (0.84, −1, 0.65), aimed at (0, 0, 2.59) with world +Z as the up guide. Keep the 10-stud span. Check that the chipped horn and gold flank diamond appear on the same near side. Inspect the thickness of the muzzle, the staggered shoulder plates and the gaps between the legs.

</details>

The example uses solid colors and modeled square accents. To test the single-texture path, supply a tile separately, remove the small repeated accents and tile the entire model. Check every face for coverage. Avoid doubling the pattern.
