# Prompts for the modeling steps

[Claude implementation prompt](Claude-Prompt.md) · [Workflow](Workflow.md) · [Visual examples](references/README.md) · [Six-view test](examples/copperback/README.md)

Use these inside Buildwind. The [implementation prompt](Claude-Prompt.md) tells Claude how to build the feature. The prompts below describe the individual jobs an image or vision model performs. Replace the braces with job data and attach the referenced images at each step. Keep each result tied to its input revision.

Use the [style guide](Styles.md) and [built-in editor](Built-in-Blender.md) for every stage. The host attaches the same version ID and input revision to the request and result. Keep style settings separate from protected geometry and source evidence.

## 1. Read the references

```text
Read {creator_request} and inspect {reference_panels}. Identify the selected subject, pose, front direction, intended size and moving parts. Assign each panel or timestamp a role and name the exact feature it supports. Combine evidence only for matching subjects and poses.

Resolve {style_choice}, {detail_level} and {part_overrides} against {style_presets}. For Auto, propose a preset and give one visual reason. For Match Reference, extract shape language and finish from the chosen style panel. Do not copy that panel's subject. Keep physical units separate from surface patterns.

Return a short brief, a list of features to preserve, a list of uncertainties and the six directions still needed. Give each claim a source ID or mark it inferred. Separate geometry, surface color, lighting and scene props. Ask one focused question only when conflicting evidence changes the silhouette or how the asset works.
```

**Example.** “Use the folded white owl from R01, R02 for the stripe, R13 for layout.” The brief should keep two folded wings. R02 tells us where the stripe goes when those wings open. The purple owl, red scales and player silhouette stay out.

## 2. Generate a view

Use one shared design for the set. If a provider supports joint generation, request all six together and split them into independent files. Otherwise pass the same approved design, scale and matching landmarks into every request. A shared random seed alone cannot establish agreement.

```text
Show {subject} in the locked {pose} from {view}. Apply {style_id} at {detail_level} with {part_overrides}. Keep the same geometry rules, material boundaries and stud spacing across the set. Use {master_image}, {approved_features} and {role_scoped_references}. Camera position is {axis} relative to the center. Screen up is {up}. Use an orthographic camera covering {span_studs} studs across the square image.

Keep these landmarks fixed in this view using {projected_landmarks}. Preserve the same part sizes, color boundaries and physical sides. Show only the surfaces visible from here. Keep the full silhouette inside the frame, including every extremity. Use even light and a plain contrasting background. Omit labels, outlines from the source sheet, cast shadows, props and grid lines.
```

For Copperback’s **right camera**, the nose points toward screen left. The near flank has a diamond. The taller, farther horn can rise above the nearer chipped horn. Do not shorten the far horn to make the chip more obvious.

### Repair one conflicting view

```text
Revise only {view_id}. Keep {other_view_ids} locked. The current view shows {observed_error}. Use {evidence_ids} to restore {expected_feature} inside {region}. Preserve camera, framing, pose, palette and all unrelated features. Return the corrected view and flag anything the available evidence cannot resolve.
```

If the provider cannot constrain a local edit, generate a candidate and compare the whole view before accepting it. Keep the original if an unrelated feature changed.

## 3. Match the parts

```text
Inspect {six_approved_views} together with {detail_references}. Assign one stable ID to each physical part. Match it across directions using attachments, landmarks and shape. For each view report visible, partly hidden, hidden or uncertain. Record a visible region only when pixels support it.

For each part propose parent, local center, size, rotation, geometry, joint and pivot, surface, symmetry exceptions, evidence IDs and inferred fields. Identify required openings and gaps. Store unknown values as null. List conflicts separately. Do not count the same part twice because it appears in two views.
```

Use normalized image boxes in the order `[left, top, right, bottom]`, measured from the image’s top-left corner. Store 3D measurements in studs. A box around visible pixels gives only a lower bound on the size of a partially hidden part.

## 4. Plan the Blender build

```text
Given {approved_parts}, {locked_ids}, {existing_objects} and {supported_operations}, propose an ordered set of changes. Begin with the main volumes. Place attachments in parent-local coordinates. Preserve gaps and silhouettes. Leave paint, highlights and fine repeating patterns for the materials pass. List the parts and required measurements that are still unresolved.

Apply {style_recipe} to unlocked parts only. Respect {part_overrides} and {mesh_budget}. Keep the existing part IDs, pivots and attachment points. Assign new guards their own child IDs. If a request conflicts with a lock, report the affected part and keep it unchanged.

For Stud, bind {texture_id} to every face of every mesh, including bevels, facial features, claws, horns and tiny details. Apply the same rule to new parts. Compute repeat size from {tile_grid} and {stud_spacing}. Fit tiny parts by reducing both UV repeat dimensions proportionally. Keep the base opaque and use image alpha to blend in the tinted detail. If the image is missing, request it. Respect locks and list unresolved conflicts. Check the actual Blender mesh and report total faces, covered faces and missing part IDs. Never generate a mesh for each stud.

Return structured operations supported by the host. Each change must name its target, parameters, dependencies and the view that can verify it. Never emit executable code, filesystem commands or arbitrary paths.
```

The app validates IDs, allowed operations, finite dimensions, parent cycles, locks and collection ownership. Its bundled Blender worker executes validated changes, saves a checkpoint and returns real object IDs and renders. Render the blockout before asking for detail operations.

| What the player notices | Build choice | How to check |
| --- | --- | --- |
| A feather tip, fang, horn or fin breaks the outline | Give it thickness and a real attachment | Inspect the profile and a three-quarter view |
| A mouth opens or a wing folds | Give the moving part a pivot and clearance | Test both extremes and intermediate positions |
| A stripe crosses a wing or shell | Map the marking across connected surfaces | Inspect both sides of the seam |
| A stud pattern repeats across panels | Share the creator's image at a fixed physical size | Compare a small panel and a large panel side by side |
| A dark patch appears in only one lit photograph | Keep it uncertain until another view supports it | Check a neutral render before adding color or cutting a hole |

## 5. Diagnose a mismatch

For a block-by-block reconstruction, use the [reference matching prompt](Model-Trace/Claude-Prompt.md) and the [comparison rules](Model-Trace/Compare-and-Repair.md) alongside this step.

```text
Compare {approved_views} with {renders}, {part_masks}, {measurements} and {locks}. Identify the largest meaningful mismatch. First check camera settings and pose, then part count and side, silhouette, attachment, color and texture. Separate actual measurement from visual judgment.

Return the affected IDs, evidence, likely cause, smallest proposed change, protected IDs and the checks to rerun. If evidence is insufficient, request a particular angle or mark the detail inferred. Never invent a measurement. If a lock prevents the fix, explain what the creator would have to unlock.
```

**Example diagnosis.** “The right view has an empty flank. The left view shows the diamond. Both silhouettes still match. Move only the diamond to the creature’s left flank, then check both sides, the underside and the existing horn positions.”

## 6. Apply an edit without starting over

```text
Classify {edit_request} as an edit to the active version, a new style version or a comparison. Resolve "this" using {selected_part_ids}. Given {current_version}, {part_inventory}, {locks} and {supported_operations}, list what changes, what must stay fixed and what must be checked. For a style switch, return the source revision and proposed style settings for a separate version. For a local edit, return only the allowed operations on the selected parts. For a comparison, leave both versions unchanged.
```

| Creator request | Change | Preserve and verify |
| --- | --- | --- |
| “Make the last plate half as tall.” | Shorten `plate_06` along its local height axis about the base. | Keep its attachment, the other five plates and the camera. Review all six projections. |
| “Try Voxel.” | Start a separate Voxel version. Review new target views, build stepped forms and compare at the same camera angle. | Preserve identity and the earlier model. Verify the jaw still opens. |
| “Make the studs smaller.” | Reduce center spacing and recompute repeat dimensions across the whole Stud version. | Keep the meshes, original colors, full coverage and part IDs. |
| “Fix the bottom view.” | Replace only that view. Recheck the parts it supports. | Keep the five locked images. If the change disagrees with one, show the conflict. |
| “Undo.” | Restore the previous accepted revision. | Discard late results from the rejected revision. Reuse unchanged files. |

After any edit, mark affected exports stale until rebuilt. Show which checks passed, which failed and which still need review.
