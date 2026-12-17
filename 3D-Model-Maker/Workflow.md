# 3D Model Maker workflow

[Vault](../README.md) · [Prompt for Claude](Claude-Prompt.md) · [Visual guide](references/README.md)

## 1. Turn uploads into a design brief

Accept a description, many reference images and one texture image in its own slot. Let users mark an image as **Shape**, **Style**, **Detail** or **Color**, crop to the relevant object and pin a primary shape reference. Give every upload a stable ID. Group duplicates and process large sets in batches, keeping the IDs and full-resolution originals for detail checks.

Use the [reference gallery](references/README.md) to identify what each example contributes. On a sheet, select the row, panel and variant as well as the file. Tag each panel by subject, age, pose, angle and role. Keep the original file ID and crop coordinates. A single file can contain several subjects or duplicate views.

For a video, pick clear frames at changes of angle or pose. Save the timestamp, subject and visible parts. Use a joint in motion to locate its pivot. Do not combine several instants into one pose. See the [clip timestamps](references/README.md#motion-and-turnarounds). If video analysis is unavailable, accept still frames in the same reference slots.

Record the object's front, pose, target size in studs, moving parts, style and must-keep details. If the size is unknown, show a suggested dimension beside a scale guide. Ask about conflicts that would change the silhouette or function. Otherwise label the assumption and allow edits. Explicit creator instructions take priority, followed by pinned references, other relevant uploads and finally generated guesses.

Example brief — A squat four-legged stone creature, 8 studs long, with one broken horn on its own left, a hinged jaw, six back plates and a tiled stud texture on stone only. Keep the eyes and teeth smooth.

## 2. Generate one design from six directions

Create a master design using the brief and pinned images. Use that same design as visual conditioning for every view. Keep the pose, dimensions, colors and part counts fixed. Generate six individually accessible images and display them in a 3 × 2 sheet. Keep labels and measurement guides on a separate overlay so they never become geometry.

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

### Reusable image prompt

> Draw the exact same {asset} from {view}, using {master_design} and {reference_ids}. Preserve {locked_features}, {pose}, {dimensions}, {palette} and all asymmetries. The camera looks from {camera_axis} toward the center with {up_axis} pointing up. Use a straight orthographic view. Show the entire object with clear boundaries between parts, uniform lighting and a plain {background} backdrop. Show only surfaces visible from this camera. Leave room around every extremity. Omit labels, grids, perspective, shadows, props and scenery.

### Review before reconstruction

Compare opposite silhouettes after accounting for camera orientation. Check shared dimensions across adjacent views, count repeated parts and trace landmarks such as hinge centers, feet and horn tips. If the top shows five plates and the side shows six, fix the conflicting image using the pinned evidence. Never silently average the counts. Allow **Regenerate view**, **Lock view** and **Approve design**. Flag unresolved conflicts before proceeding.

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

1. Create a dedicated collection for this job. Save a checkpoint and preserve unrelated scene objects. Set a documented conversion between studs and Blender units.
2. Align the six reference planes outside the render collection. Use front and side measurements to place simple volumes. Cross-check the top and bottom for footprint, thickness and openings.
3. Render the blockout from the same cameras. Fix major silhouette and scale differences before detailing. Flat image planes are only guides.
4. Build each part with suitable primitives, extrusions, curves or custom meshes. Cut real openings where needed. Use small bevels for readable edges, mirror only verified symmetric parts and retain editable modifiers in the source file.
5. Name objects by part ID. Parent parts and set pivots at joints. Test the jaw open and closed. Keep intentional seams and eliminate unintended gaps, floating pieces and overlapping faces.
6. Save an editable checkpoint before preparing a separate export copy.

## 5. Apply the single texture

Offer **Tile**, **Atlas** and **Decal** modes with a preview. A repeating stud texture should keep the same physical spacing across large and small faces. For example, with a one-stud tile an 8 × 3 stud face spans 8 × 3 UV repeats. Align adjacent patterns, check corners and avoid stretching. For an atlas, keep islands within their assigned regions. For a decal, preserve aspect ratio and place it only on the selected surface.

Reuse the uploaded image across selected parts. Use solid material colors for surfaces that should stay smooth. Preserve the original file. Preview seams, orientation and repeat density on the export copy. If the target importer loses repeats or tint, bake the approved appearance to a derived atlas and label it as an export derivative. With no upload, use solid colors and let the creator add the texture later.

## 6. Compare, repair and export

Render six matching views with the same camera scale, plus a three-quarter preview. Offer a reference/render slider and silhouette overlay. Compare outlines, landmark positions, part counts, color boundaries and texture spacing. Use masks for geometry checks so lighting changes do not trigger shape edits.

Suggested starting checks are at least 90% silhouette intersection-over-union per view and landmark error below 3% of the canvas width. Intersection-over-union divides shared mask area by combined mask area. These are configurable review targets. A missing horn or blocked opening still fails even with a high score. If masks are unreliable, mark the metric unavailable and show manual review.

Repair the largest mismatch first, rerender all affected views and retain the best checkpoint. Stop after three automatic repair passes or when progress stalls. Show remaining differences with **Edit part**, **Retry** and **Accept as is**. Keep approved parts locked unless the creator unlocks them.

Check normals, duplicate faces, unintended open edges, UVs, triangle count, scale, pivot placement and moving-part clearance. Prepare a simple collision plan. Export an editable .blend, an FBX import copy with its texture files, preview sheet and report listing assumptions, part IDs, dimensions, measurements and remaining issues. Reimport the export into a clean scene to check bounds and materials. When Roblox Studio is connected, verify scale, orientation, collisions and appearance there. Mark Studio checks **Untested** if unavailable.
