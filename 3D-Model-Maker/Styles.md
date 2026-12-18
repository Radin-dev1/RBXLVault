# Buildwind model styles

[Claude prompt](Claude-Prompt.md) · [Built-in Blender](Built-in-Blender.md) · [Six-view workflow](Workflow.md) · [Creator references](references/README.md)

**Pick a look before generating the six views.** These Blender renders show the same eight-stud-long Copperback from the same camera. Compare the horn, cheeks, shoulders and feet. Open any render at full size.

| Stud | Low Poly | Voxel |
| --- | --- | --- |
| [![Stud Copperback](examples/styles/stud.png)](examples/styles/stud.png) | [![Low Poly Copperback](examples/styles/low-poly.png)](examples/styles/low-poly.png) | [![Voxel Copperback](examples/styles/voxel.png)](examples/styles/voxel.png) |

| Smooth | Classic Blocky | Armored |
| --- | --- | --- |
| [![Smooth Copperback](examples/styles/smooth.png)](examples/styles/smooth.png) | [![Classic Blocky Copperback](examples/styles/blocky.png)](examples/styles/blocky.png) | [![Armored Copperback](examples/styles/armored.png)](examples/styles/armored.png) |

The pictures are style examples. Use the [original six views](examples/copperback/README.md) for the reconstruction test. Some of the plates disappear behind the shoulders at this angle.

### Stud texture close-up

[![Copperback with stud.webp mapped across all 148 parts](examples/styles/stud.png)](examples/stud/README.md)

**Stud covers the entire model.** Copperback uses one packed image, **stud.webp**, across all 148 parts and 4,436 faces. Zoom in on the teeth, eyes, claws, horns, gems and tail. The texture follows the original colors, including the highlights and beveled edges.

[Inspect the six textured views and Blender material settings](examples/stud/README.md).

## What each choice builds

| Preset | Shape and surface | Control in Buildwind | Check at gameplay distance |
| --- | --- | --- | --- |
| **Stud** | Build broad beveled panels. Tile the real stud image across every mesh face, including small details, bevels and undersides. | Image, spacing, alignment and fit for small parts | Check for zero missing faces. The eyes, teeth and gems keep their colors and show the pattern. |
| **Low Poly** | Shape the cheeks, shoulders and horns with purposeful flat planes. Taper the tips. Use larger faces on quiet areas. | Facet size, edge sharpness | A neutral gray render still shows the planes. The jaw and horns keep their outline. |
| **Voxel** | Snap volumes to a shared cubic grid. Keep staircase edges and a limited palette. Merge adjacent coplanar faces within each part and remove interior faces inside that part. | Cell size in studs, grid origin | Steps show on the horn and tail. The feet and jaw can still move independently. |
| **Smooth** | Round the big forms with bevels or subdivision. Use smooth normals and deliberate sharp creases. Keep facial markings crisp. | Roundness, subdivision limit | The skull curves in profile. Eyebrows and the mouth remain separate. |
| **Classic Blocky** | Use a few large rectangular pieces for the head, body, legs and feet. Add short bevels and simple color panels. | Block size, bevel width | The outline reads in a thumbnail. Large surfaces stay quiet. |
| **Armored** | Fit overlapping plates to a base body. Give the guards depth, raised rims and a few bright accents. Parent each guard to its moving part. | Coverage, thickness, trim color | Bend the legs and open the jaw. Guards clear the joints and the flank emblem is visible. |

**Stud describes a surface. Voxel describes a shape.** For “a low poly dragon in Stud style,” keep the faceted silhouette and texture every part. For “eight studs long,” set the size and leave the style alone. For “armored owl,” keep the folded wing anatomy under the armor. [Owl feathers](references/README.md#faceted-owl), [collectible pets](references/README.md#studded-pets) and [boss creatures](references/README.md#armored-creatures) show different levels of detail.

## Creator controls

1. **Style** shows the six cards above. **Auto** proposes a preset and gives one reason. **Match Reference** lets the creator pin a style image independently of the shape reference. Show the resolved preset and overrides before generation. An explicit selection wins over inference.
2. **Detail** offers Light, Standard and High for every style. Change the amount of secondary geometry, bevel segments and texture resolution within the project's budget. Keep the chosen style, essential shapes, moving gaps and target dimensions. Show measured triangle and material counts once a build exists.
3. **Texture** accepts one source image. Choose the mapping mode and physical size. Stud automatically includes every mesh, even pieces added after generation. Prefer the creator's uploaded tile. Otherwise use the packaged stud image and show its name. If neither image is available, keep the base color, mark the texture missing and offer **Choose texture**. Never substitute generated dots, separate cubes or a pattern painted into the preview.
4. **Generate** builds the selected version. **Compare styles** lets the creator select two or more looks, see the number of builds and start them deliberately. Keep a separate six-view set for each look. Show generated drafts separately from the finished Blender previews.
5. **Save preset** stores a name, base style, overrides, detail and optional material settings. Reuse it for the next creature without copying the first creature's shape, images or private texture.

### Presets for Claude

The [starter preset file](Style-Presets.json) pairs every card with its thumbnail, ID and starting settings for Copperback. Treat these values as editable suggestions. Adapt them to the model's size and budget. Bundle the thumbnails with the app. Resolve Auto and Match Reference to a listed ID before applying overrides.

The example creates Stud version `v2` from revision 3 of `v1`. Apply `texture_01` to every mesh face. Before export, count the textured faces on the evaluated model, including geometry produced by modifiers. Show the names of any missed parts. If a material lock prevents coverage, flag the conflict and wait for the creator to unlock it before claiming a complete Stud build.

## Keep every version editable

Start a new version from the selected revision when the creator changes a style. Copy the approved brief, pose, scale, camera setup, part IDs, locks and texture assignments. Preserve the shape evidence and part relationships. Generate fresh target views for intended shape changes. Compare each build with **its own** approved targets.

A lock can protect shape, position or finish independently. If a lock conflicts with a preset, keep the locked feature and show the exception. When a change would break a required attachment, pause that change and offer to keep the old part or unlock it. Match physical parts by stable IDs even when their topology changes. Give new armor its own child IDs.

In **Compare**, synchronize orbit, zoom and the six cameras. Show a shared scale, changed parts, bounds, triangle counts and texture use. **Keep this version** selects the active copy. **Go back** restores the prior selection with its edits and exports intact. Retrying one version must leave the others untouched.

## Try it with Copperback

> Make a Low Poly version of my Stud Copperback. Keep the chipped left horn, four feet, all six amber plates and the single left-flank diamond. Keep the stud texture on every part, including the new facets. Show both versions from the same side.

- The new cheeks and plates have visible facets. Every part retains the stud pattern, including the boots, eye highlights and claws. The original Stud version is unchanged.
- Compare both sides and the top. The horn chip and flank diamond stay on the creature's own left. Count all six plates, including the smallest one near the tail.
- Shorten the last plate in the new version, switch to Stud, then return. The edit belongs only to Low Poly. Undo it there and verify both versions after reopening the project.
- Repeat with Voxel, Smooth, Classic Blocky and Armored. Check the distinct visual behavior in the table and the [built-in editor tests](Built-in-Blender.md#acceptance-tests).
