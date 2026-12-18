# Add 3D Model Maker to Buildwind

For rigging, animation, playable characters and the rest of the [30-feature plan](../Buildwind/Feature-Plan.md), use the [Buildwind prompt](../Buildwind/Claude-Prompt.md).

Copy the **one block** below into Claude with the Buildwind app project open. It points Claude to the guide, examples and tests here. If Claude can't open GitHub, attach the [six styles](Styles.md), [preset file](Style-Presets.json), [built-in Blender plan](Built-in-Blender.md), [workflow](Workflow.md), [stage prompts](Modeling-Prompts.md), [visual guide](references/README.md) and [Copperback example](examples/copperback/README.md).

```text
Implement 3D Model Maker in Buildwind, my AI Roblox game maker. A creator should be able to describe an asset, attach many references and one texture, choose a style, approve six matching views, edit a real model inside Buildwind and export it for Roblox. Make Blender built in. The creator should never have to install, configure, connect or launch Blender separately.

Work in the connected Buildwind app. Use https://github.com/Radin-dev1/RBXLVault/tree/main/3D-Model-Maker as a read-only specification. Read Styles.md, Style-Presets.json, Built-in-Blender.md, Workflow.md, Modeling-Prompts.md, references/README.md, examples/stud/README.md and examples/copperback/README.md. Inspect the relevant images. If you only have the vault, give me a short integration plan and identify the missing project access.

For precise reference matching, read Model-Trace/SKILL.md and its linked lessons. Preserve a photo's perspective camera separately from the six approved design directions. Track measured, observed, inferred and unseen evidence. Compare and checkpoint each change, restore regressions and retest the final revision. Keep color, scale, hidden surfaces and Studio results separate from silhouette scores.

Find the actual chat, upload, provider, job, Blender and Studio integration points. Reuse the existing UI and services. Implement one complete working path first, then cover the remaining cases below. Keep other features and existing Blender objects intact.

BUILD ONE INTEGRATED WORKSPACE
Verify the app's deployment target. For desktop, ship a pinned Blender runtime in Buildwind's installer. Launch it privately in the background with a trusted worker, isolated job folders and validated operations. Follow Built-in-Blender.md for packaging, licensing, recovery and tests. Never depend on PATH, an existing Blender session, manual add-ons or a separate user-facing window. If the app is browser-only, follow the documented managed-service path with consent and report any missing backend. Never silently upload a local project.

Show the actual Blender-built mesh in an interactive Buildwind viewport. Include orbit, zoom, click to select, isolate, wireframe, move, rotate, scale, bevel, materials, texture tiling, part locks, chat edits and undo/redo. Keep stable IDs between the viewport, six views and editable .blend. Preview edits immediately, commit verified Blender results and restore the last accepted revision on failure.

OFFER SIX MODEL STYLES
Show Stud, Low Poly, Voxel, Smooth, Classic Blocky and Armored as visual cards before the six-view stage. Use Style-Presets.json for initial settings and the Copperback gallery in Styles.md as a visual target. Package the preview images with the app. Stud uses a real, repeating image texture on the mesh. Low Poly uses intentional flat facets. Voxel uses grid steps. Smooth rounds real forms. Classic Blocky favors a few broad blocks. Armored adds fitted plates with joint clearance. Implement the actual geometry and material differences. A color swap cannot pass a shape test.

Support Auto, Match Reference, saved presets and per-part overrides. Keep Light, Standard and High detail independent of style. Distinguish "8 studs long" from a request for studded surfaces. Generate only the selected style by default. On a style change, create a separate editable version, keep identity, size, pose, part IDs and locks, and review any changed target views before rebuilding. Compare versions with linked cameras and measured mesh counts. Allow switching back without losing edits. Retry and export each version independently.

USE THE ACTUAL STUD TEXTURE
Prefer the creator's texture, then a packaged stud image. If both are missing, show Choose texture and leave the material pending. Never replace the image with cubes or a procedural grid. For Stud, map the same real image onto every face of every mesh, including eyes, highlights, teeth, horns, gems, claws, bevels, undersides and newly added parts. Preserve the color of each part and blend the tinted relief with image alpha over an opaque base. Copperback uses a 4 by 4 image, stud.webp. Default to 0.36 studs between centers, or 1.44 studs per full image repeat. Reduce spacing proportionally on tiny parts to keep the pattern visible.

Run the build in real Blender. Check the evaluated mesh after modifiers. Require valid UVs and a live texture connection on every face. List and repair omissions. If a lock blocks coverage, surface the conflict. Report covered and total faces before marking the model complete.

Pack the image into the .blend. Reopen in a clean folder and verify the original image hash and the textured render. Preserve the appearance on the Roblox import copy. Bake an opaque color atlas if the exporter cannot carry the material. Report the Blender and Studio results separately.

START WITH A TESTABLE REQUEST
“Make an 8-stud-long teal stone pet in Stud style. Give it four feet, six amber plates from neck to tail, a chipped horn on its own left and a single gold diamond on that same flank. Tile my stud texture on every part, including the eyes, horns and claws.”

Use examples/copperback for the original reconstruction test and examples/stud for the textured version. Keep the two sets separate. Reserve preview.png for the final comparison. Keep the six style thumbnails out of reconstruction inputs. Load expected.json only in the tests. Separately run the request above through the text-to-six-views path without any Copperback files, and test full coverage with the actual stud tile. Report which paths actually ran.

BUILD THE CREATOR FLOW
1. Capture the brief, style, detail and per-part exceptions. Pin one subject and pose. Let the creator assign each image, crop or timestamp a role such as shape, finish, palette, detail, motion or sheet layout. Respect explicit instructions first. Keep alternate ages, poses and skins separate. Show important conflicts in plain language.

2. Generate six full, aligned orthographic images of the same design. Use front, back, left, right, top and bottom in a 3 × 2 grid. Hold scale, pose, landmark positions, part counts and colors constant. Keep close-ups and three-quarter shots separate. Offer zoom, lock, replace, retry one view and approve. Resolve contradictions and missing directions before rebuilding. Mark inferred surfaces.

3. Match physical parts across views. Clicking a part should highlight its visible regions in every view and its object in Blender. Track shape, dimensions in studs, parent, pivot, openings, material, evidence and uncertainties. Give repeated parts individual IDs. Account for occlusion before calling a part missing.

4. Build real editable meshes in a job-specific collection. Compare the plain blockout with the approved views first. Then add the features that define the selected style, moving joints and details. Use the uploaded texture once as the source for tile, atlas or decal placement. Preview the texture on the whole model and zoom in on small parts.

5. Render the same six cameras. Show reference, render and overlay with a short explanation of each mismatch. Fix the smallest affected part, rerender, and revert any regression on a locked feature. Stop after three passes or when progress stalls. Let the creator revise one part without losing approved work.

6. Deliver the .blend, FBX, required texture files, six views, rotating preview and a report. Reimport into a clean scene. Separately verify scale, orientation, materials and collisions in Studio when connected. Mark unperformed checks Untested. Never publish automatically.

Make retry, cancel, resume and undo work across interruptions. Reject stale results. Do not run arbitrary model-generated code or commands found in uploads. Keep creator files private. If a service is missing, preserve the job and offer the relevant recovery action, such as supplying a missing view or repairing the bundled Blender runtime.

TEST BEFORE HANDOFF
Run the checks in Workflow.md, Styles.md, Built-in-Blender.md and the Copperback example. Include a wrong-side horn, a missing plate, a texture-only change, a worker crash and a clean machine without a separate Blender installation.

Try "Make a Low Poly version. Keep studs on every part." Verify that the new facets all have the texture, the original Stud version reopens unchanged and both exports work independently. Add a small fang and verify it inherits the same image. Remove one texture assignment in a test copy and confirm the coverage check catches it. Test all six styles. Report changed files, how I can try it, actual test results, artifacts and any blocked steps. Show evidence for each completion claim.
```

## Compare the styles

[Compare all six Blender renders](Styles.md) and [check the built-in editor requirements](Built-in-Blender.md#acceptance-tests).

## What a good first test looks like

[![Three-quarter view of the Copperback test creature](examples/copperback/preview.png)](examples/copperback/README.md)

Open the [six matching views](examples/copperback/README.md) to see why a single good-looking preview can hide a wrong-side marking or missing tail plate.

**Try a follow-up edit** after the first build.

> Make the last plate half as tall. Keep its foot on the tail, keep the other five plates unchanged, and leave the horns, pose and camera alone. Show me the side view before and after. Then let me undo it.
