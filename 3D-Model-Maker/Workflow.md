# 3D Model Maker workflow

[Vault](../README.md) · [Prompt for Claude](Claude-Prompt.md) · [Visual guide](references/README.md) · [Stage prompts](Modeling-Prompts.md) · [Six-view test](examples/copperback/README.md)

## 1. Turn uploads into a design brief

Accept a description, many reference images and one texture image in its own slot. Let users mark an image as **Shape**, **Style**, **Detail**, **Color**, **Motion** or **Layout**, crop to the relevant object and pin a primary shape reference. Give every upload a stable ID. Group duplicates and process large sets in batches, keeping the IDs and full-resolution originals for detail checks.

Use the [reference gallery](references/README.md) to identify what each example contributes. On a sheet, select the row, panel and variant as well as the file. Tag each panel by subject, age, pose, angle and role. Keep the original file ID and crop coordinates. A single file can contain several subjects or duplicate views.

For a video, pick clear frames at changes of angle or pose. Save the timestamp, subject and visible parts. Use a joint in motion to locate its pivot. Do not combine several instants into one pose. See the [clip timestamps](references/README.md#motion-and-turnarounds). If video analysis is unavailable, accept still frames in the same reference slots.

Record the object's front, pose, target size in studs, moving parts, style and must-keep details. If the size is unknown, show a suggested dimension beside a scale guide. Ask about conflicts that would change the silhouette or function. Otherwise label the assumption and allow edits. Explicit creator instructions take priority, followed by pinned references, other relevant uploads and finally generated guesses.

Example brief — A squat four-legged stone creature, 8 studs long, with one broken horn on its own left, a hinged jaw, six back plates and a tiled stud texture across every part from the eye highlights to the foot pads.

### Pick a model style

Show the [six visual presets](Styles.md) before making the sheet. Resolve Auto or Match Reference into an editable preset. Record its ID, detail, material settings and any per-part overrides. Treat size in studs and studded surfaces as independent instructions. Use one style recipe throughout the six views, part plan, Blender build and checks.

A style change creates a new version with its own references, checkpoints and exports. Preserve the approved identity, size, pose, camera setup and locks. Reuse unaffected evidence, then review the changed targets. A simple texture edit can reuse the existing geometry.

## 2. Generate one design from six directions

Create a master design using the brief and pinned images. Record the exact subject, pose, size, palette, counts, side-specific markings and permitted variations. Use the [view-generation and repair prompts](Modeling-Prompts.md#2-generate-a-view) with the same record for each image. Use that same design as visual conditioning for every view. Keep the pose, dimensions, colors and part counts fixed. Generate six individually accessible images and display them in a 3 × 2 sheet. Keep labels and measurement guides on a separate overlay so they never become geometry.

Use orthographic projection, even diffuse lighting, a contrasting plain background, square canvases, consistent pixels per stud and enough margin for the longest dimension. Target 1024 × 1024 or higher per view when supported. No perspective, cast shadows, floor, scenery, cropping, text or dramatic pose changes.

| View | Camera position in Blender | Screen up | Dimensions to match |
| --- | --- | --- | --- |
| Front | −Y | +Z | width × height |
| Back | +Y | +Z | width × height |
| Left | −X | +Z | depth × height |
| Right | +X | +Z | depth × height |
| Top | +Z | +Y | width × depth |
| Bottom | −Z | +Y | width × depth |

All cameras look at the same bounding-box center. Left and right name the camera side in this coordinate system. Map character anatomy separately. A creature facing −Y has its own left on +X. The broken horn appears on the viewer's right in the front view and left in the back view.

Use the [red dragon sheet](references/README.md#the-six-views) as a layout example. A close-up, a second pose and a three-quarter shot each belong in the detail area. They cannot fill a missing straight view. Show generated views and uploaded evidence with different badges. An approved generated view still contains design choices, so preserve the source of each decision.

### Keep the camera honest

Use one fixed target and one world-space span across all views and repair passes. For example, an 8-stud creature in a 10-stud square has 10% room at each end. At 1024 pixels the scale is 102.4 pixels per stud. A 4.3-stud-wide front view should occupy about 440 pixels. Enlarging that view to fill the frame would make the body look twice as wide.

For each camera, screen right is the cross product of screen up and the direction from the target to the camera. From the common center, move a landmark along screen right and up, multiply each distance by the pixels per stud, then add the horizontal offset to the image center and subtract the vertical offset. Use this to check shared landmarks. Store an uploaded photo's crop, scale and orientation separately. Only measure it as an orthographic view if its projection supports that.

See [Copperback’s six views](examples/copperback/README.md) for a measured example. If an output clips the subject, fix framing across the set or regenerate the drifting image. Never shrink a single view to hide a mismatch.

### Reusable image prompt

> Draw the exact same {asset} from {view}, using {master_design} and {reference_ids}. Follow {style_id}, {detail_level} and {part_overrides} in every direction. Preserve {locked_features}, {pose}, {dimensions}, {palette} and all asymmetries. The camera looks from {camera_axis} toward the center with {up_axis} pointing up. Use a straight orthographic view. Show the entire object with clear boundaries between parts, uniform lighting and a plain {background} backdrop. Show only surfaces visible from this camera. Leave room around every extremity. Omit labels, grids, perspective, shadows, props and scenery.

### Review before reconstruction

Compare opposite silhouettes after accounting for camera orientation. Check shared dimensions across adjacent views, count repeated parts and trace landmarks such as hinge centers, feet and horn tips. If the top shows five plates and the side shows six, first check whether one plate is hidden. If all six should be visible, fix the conflicting image using the pinned evidence. Never silently average the counts. Allow **Regenerate view**, **Lock view** and **Approve design**. Flag unresolved conflicts before proceeding.

## 3. Build a part inventory

Segment the object in each view. Match the same physical part across views by its location, color, boundaries and attachments. Give separate IDs to repeated parts. Show a numbered outline when the creator selects a part. Include small features, holes, seams, sockets and negative space. Distinguish actual geometry from painted markings and shading.

For each part record its ID, parent, supporting views and source IDs, shape, dimensions, center, orientation, material, UV treatment, pivot, movement, symmetry exceptions and confidence. Use studs for dimensions and parent-local coordinates for editable attachments.

| Example ID | Geometry and connection | Evidence and decision |
| --- | --- | --- |
| body | Beveled box with tapered chest, root | Front gives width, side gives depth, top checks taper |
| jaw | Separate lower wedge, hinge at rear corners | Side locates hinge, front measures gap, interior unseen |
| horn_L | Short tapered mesh with chipped tip | Front and top confirm break, exclude from mirroring |
| plate_01 … plate_06 | Six individually positioned wedges | Count from top, derive heights from side |

Six views cannot reveal every recessed or internal surface. For the jaw, ask for an open-mouth reference if the interior matters. Otherwise propose a simple recessed interior tagged **Inferred**. A generated cutaway is a design suggestion. Keep it distinct from uploaded evidence.

### Example of a part record

This example uses the [owl sheets](references/README.md#faceted-owl). The shoulder center and dimensions remain unknown until the design is measured. Mirror only the geometry confirmed on both sides.

```json
{
  "id": "wing_L",
  "parent": "torso",
  "side": "creature_left",
  "pose": "folded",
  "evidence": [
    {"source": "R01", "panel": "upper left", "use": "folded silhouette"},
    {"source": "R02", "panel": "upper left", "use": "stripe path and feather order in spread pose"}
  ],
  "shape": "overlapping tapered feather meshes",
  "sizeStudsXYZ": null,
  "centerParentStudsXYZ": null,
  "pivot": {"location": "shoulder", "parentStudsXYZ": null, "status": "inferred"},
  "surface": {"colors": ["white", "cobalt"], "useUploadedTexture": false},
  "check": "Open the wing without duplicating feathers or breaking the stripe."
}
```

Fill required measurements from the approved views before creating the part. Keep inferred values editable and show their supporting evidence. Never turn a missing dimension into a zero-sized mesh.

## 4. Reconstruct in Blender

Run the [bundled Blender worker](Built-in-Blender.md) inside the Buildwind workflow. Show its real mesh in the viewport and keep selection in sync with the part list, chat and six views. Save each accepted edit as a revision of the selected version.

1. Create a dedicated collection for this job. Save a checkpoint and preserve unrelated scene objects. Set a documented conversion between studs and Blender units.
2. Align the six reference planes outside the render collection. Use front and side measurements to place simple volumes. Cross-check the top and bottom for footprint, thickness and openings.
3. Render the blockout from the same cameras. Fix major silhouette and scale differences before detailing. Flat image planes are only guides.
4. Apply the [selected style](Styles.md#what-each-choice-builds) with suitable primitives, extrusions, curves or custom meshes. Keep editable groups and pivots when simplifying the export copy. Cut real openings where needed. Use small bevels for readable edges, mirror only verified symmetric parts and retain editable modifiers in the source file.
5. Name objects by part ID. Parent parts and set pivots at joints. Test the jaw open and closed. Keep intentional seams and eliminate unintended gaps, floating pieces and overlapping faces.
6. Save an editable checkpoint before preparing a separate export copy.

## 5. Apply the single texture

Offer **Tile**, **Atlas** and **Decal** modes with a preview. A repeating stud texture should keep the same physical spacing across large and small faces. For example, with a one-stud tile an 8 × 3 stud face spans 8 × 3 UV repeats. Align adjacent patterns, check corners and avoid stretching. For an atlas, keep islands within their assigned regions. For a decal, preserve aspect ratio and place it only on the selected surface.

In Stud style, reuse one image on all faces of every mesh. Check bevels, thin parts, the underside and anything added by later edits. Fit the spacing to tiny features while preserving the tile aspect ratio. Tint each material independently. Preserve the original file. Preview seams, orientation and repeat density on the export copy. If the target importer loses repeats or tint, bake the approved appearance to a derived atlas and label it as an export derivative. For Stud, use an uploaded image first, then a packaged image. If neither exists, keep the surface solid and request the tile. Follow the [textured Copperback example](examples/stud/README.md) for the UV scale, alpha blend and packed-file check.

## 6. Compare, repair and export

For a precise reference match, use [Model Trace](Model-Trace/README.md). Keep the six design cameras and the original photo camera as separate checks. Freeze the selected thresholds before measuring changes. The [barrel example](Model-Trace/Barrel-Example.md) shows how to rebuild dependent pieces together.

Render six matching views with the same camera scale, plus a three-quarter preview. Offer a reference/render slider and silhouette overlay. Compare outlines, landmark positions, part counts, color boundaries and texture spacing. Use masks for geometry checks so lighting changes do not trigger shape edits.

Suggested starting checks are at least 90% silhouette intersection-over-union per view and landmark error below 3% of the canvas width. Intersection-over-union divides shared mask area by combined mask area. These are configurable review targets. A missing horn or blocked opening still fails even with a high score. If masks are unreliable, mark the metric unavailable and show manual review.

Check camera alignment first. A uniform offset in every part points to framing. A single displaced eye with a correct head outline points to a local edit. Fix required features before improving scores. Keep a before-and-after record of the affected IDs, the evidence, the edit and the results. Rerender all six views after geometry changes. Restore the last good checkpoint if a locked feature changes or a required check regresses. Stop after three automatic repair passes or when progress stalls. Show remaining differences with **Edit part**, **Retry** and **Accept as is**. Keep approved parts locked unless the creator unlocks them. A creator override is recorded separately from a passing test.

Check normals, duplicate faces, unintended open edges, UVs, triangle count, scale, pivot placement and moving-part clearance. Prepare a simple collision plan. Export an editable .blend, an FBX import copy with its texture files, preview sheet and report listing assumptions, part IDs, dimensions, measurements and remaining issues. Reimport the export into a clean scene to check bounds and materials. When Roblox Studio is connected, verify scale, orientation, collisions and appearance there. Mark Studio checks **Untested** if unavailable.

## 7. Verify the feature in the app

Track project ID, version ID, job ID, revision and an input fingerprint including style settings for each stage. Save approved image IDs, part IDs, lock state, provider results, Blender checkpoints and artifact paths. Reuse the last complete stage after interruption. Before applying a result, check its revision against the current job. Reject late results from a canceled or superseded request.

| Test | Expected behavior |
| --- | --- |
| Run [Copperback](examples/copperback/README.md) from text, then separately from six images | Report generation, reconstruction, edits and export independently. Keep the seventh camera out of the build inputs. |
| Submit a six-panel ice dragon (R03) or four ape variants (R14) | Count distinct directions for the chosen pose and subject. Identify the missing views. |
| Combine the white owl sheets R01 and R02 | Preserve one pair of wings, folded in the construction views. Unfolding carries the blue stripe with the feathers. Keep the violet skin separate. |
| Select the R05 Highland Calf at a baby height of 1 stud | With the example ratio enabled, the adult is 2.7 studs tall and has distinct proportions. |
| Select the R06 hammerhead or M02 wolf | Preserve the wide head in the top view. For the wolf, exclude background animals and floor. |
| Start with a closed jaw, then rotate it open | Identify inferred interior surfaces. Check teeth and jaw clearance throughout the movement. |
| Apply the 4 × 4 stud image to a 2.88 × 1.44 stud panel | See 8 × 4 studs from 2 × 1 image repeats. Reopen the packed file without the original image folder. The result must match. |
| Apply a one-stud tile to 8 × 3 and 2 × 1 stud panels | Count 8 × 3 and 2 × 1 repeats. Changing tile size updates only materials, previews and dependent exports. |
| Lock five views, retry the sixth, then immediately undo | The five file hashes stay unchanged. A late provider response cannot replace the restored image. |
| On a clean install, use the [built-in editor tests](Built-in-Blender.md#acceptance-tests) | Generate, inspect, edit, undo and export without a separate Blender setup. |
| Compare the [six presets](Styles.md) on one creature | All six looks differ as specified. The same required parts, sidedness, length and pose survive. |
| Switch Stud to Low Poly while keeping the texture everywhere | Confirm the facets and complete texture coverage. Return to Stud and verify its checkpoint and export hashes. |
| Add a fang and a beveled guard, then disconnect one material in a test copy | Both new parts inherit the image. The coverage check names the affected part and flags the incomplete version. |
| Interrupt the bundled Blender worker after the blockout and resume | Reuse matching object IDs. No duplicate limbs or changes to unrelated collections. |
| Remove vision or image-generation access | Explain the unavailable step. Accept manually provided views or part data when possible. Never silently substitute a demo asset. |
| Export, then reimport into a clean scene | Compare bounds, axes, materials, openings, pivots and required texture files. Report Studio checks separately. |

For each test record **Passed**, **Failed**, **Blocked** or **Untested** with the compared inputs, observed result, evidence and the next fix. A saved FBX alone cannot establish a successful Studio import.
