# Compare and repair a model

## Measure a silhouette and check internal features

Freeze the required views, tools, tolerances, original masks, pose, scale and camera before the first change. In precision mode try the supplied starting values of **IoU ≥ 0.93**, **absolute aspect error ≤ 3%** and **palette ΔE76 ≤ 12** per applicable view. These are example review settings. Keep the existing general workflow for ordinary design jobs.

- Silhouette IoU is the number of pixels in both foreground masks divided by the number in either mask. Reject empty or bad masks. Aspect error is candidate width-to-height ratio divided by reference ratio, minus one.
- For an overlay, mark shared pixels green, missing pixels red and excess pixels blue. Compare filled widths by row and heights by column to find the largest local error.
- A missing eye, reversed stripe or sealed socket can pass an outline check. Inspect the inner edges in a 50% overlay or Difference layer. Look at a shaded three-quarter view for pinching. Review every few accepted changes and at the end.
- Measure real size, pivot, landmark positions and required counts separately. A missing color comparison is untested. It cannot establish a color match.

## Keep or revert one block in Blender

A block is one logical change, such as a horn pair, a hinged lid or a complete barrel profile. Give each attempt a new ID. Record parent revision, affected part IDs, reference views, camera, metrics, visual checks, decision and reason. Start each attempt from the latest accepted .blend copy.

1. Build the main volume, then add one feature. Compare all required views against the same references and the current accepted revision. A partial object can improve before reaching the final target.
2. For a correction, restore the prior copy if any required silhouette worsens, absolute aspect error grows, or a locked feature changes. Check visual errors even if a numerical tool recommends keeping it. Confirm that the intended problem actually improved.
3. After a failed attempt, change the measurement or construction method. Stop after three unsuccessful automatic repairs or earlier if progress stalls. Show the remaining difference. Keep an explicit creator override separate from a passed check.
4. After a revert, reload the saved copy and compare again. Old traces, even successful ones, cannot certify a newer revision.

## Verify the exported model in Roblox Studio

Export a copy of the required meshes and textures. Reimport into a clean scene. Verify axis direction, scale in studs, pivots, material coverage, normals and attachment positions. Keep real meshes for complex geometry. A primitive proxy is useful only when the intended shape is a primitive.

Test in an isolated Studio model. Match camera view and framing, capture the model without UI, then compare the same directions. Record exact metrics only when a usable image exists. Mark visual-only evidence separately. Restore the camera, lighting and temporary backdrop. Check collision and moving joints at their limits. Record each view, tool and revision. A Blender pass cannot mark a Studio row complete.
