---
name: model-trace
description: Build or repair an editable 3D model in real Blender from photos or six references. Compare silhouettes, proportions, detail placement and textures piece by piece, then verify the Roblox export.
---

# Buildwind 3D model matching

## Choose what counts as evidence

Separate source photos, approved design views, detail crops and style references. Use the selected pose, variant and style. A folded wing and an extended wing belong to different pose checks. Record **M** for measured, **V** for visually observed, **I** for inferred and **X** for unseen. A hidden rear face can have X source evidence and an I reconstruction. An approved generated view can define the target design without proving what the original camera never saw.

| Need | Read beside this file | Decision |
| --- | --- | --- |
| One photo, several angles or a six-view sheet | [Reference views](Reference-Views.md) | Which cameras and measurements are trustworthy? |
| Incorrect shape, count, position or outline | [Compare and repair](Compare-and-Repair.md) | Which part should be kept or restored? |
| A barrel, vase or other rounded form | [Barrel example](Barrel-Example.md) | Which dimensions must update together? |
| Studs, painted stripes, seams or stretched texture | [Texture checks](Texture-Checks.md) | Which faces or UV islands need attention? |
| A complete job | [Claude prompt](Claude-Prompt.md) | What evidence should come back with the model? |

## Build one change at a time

Set the camera, one known length, required views, locked parts and acceptance criteria before editing. Start with a new job collection in real Blender. Place major masses, then appendages, small features and surface details. Each change has its own ID. A mirrored pair can share one change if the design really is symmetric.

After each change compare every required view with the same camera, pose and lighting setup. Save the accepted revision or restore the previous one. Inspect shaded geometry and internal details as well as outlines. Rerender the final revision, verify the export in a clean scene and test it in Studio when available. Keep all untested items visible in the report.
