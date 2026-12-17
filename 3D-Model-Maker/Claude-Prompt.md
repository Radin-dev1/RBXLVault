# Add 3D Model Maker to Buildwind

Copy the **one block** below into Claude with the Buildwind app project open. It points Claude to the guide, examples and tests here. If Claude can't open GitHub, attach the [workflow](Workflow.md), [stage prompts](Modeling-Prompts.md), [visual guide](references/README.md) and [Copperback example](examples/copperback/README.md).

```text
Implement 3D Model Maker in Buildwind, my AI Roblox game maker. A creator should be able to describe an asset, attach many reference images or clips and one texture, approve six matching views, and receive an editable Blender model with a Roblox import package.

Work in the connected Buildwind app. Use https://github.com/Radin-dev1/RBXLVault/tree/main/3D-Model-Maker as a read-only specification. Read Workflow.md, Modeling-Prompts.md, references/README.md and examples/copperback/README.md. Inspect the relevant images. If you only have the vault, give me a short integration plan and identify the missing project access.

Find the actual chat, upload, provider, job, Blender and Studio integration points. Reuse the existing UI and services. Implement one complete working path first, then cover the remaining cases below. Keep other features and existing Blender objects intact.

START WITH A TESTABLE REQUEST
“Make an 8-stud-long teal stone pet. Give it four feet, six amber plates from neck to tail, a chipped horn on its own left and a single gold diamond on that same flank. Tile my stud texture on the armor. Keep the eyes, horns and claws smooth.”

Use the six Copperback images and the length for a controlled reconstruction test. Reserve preview.png for the final comparison. Load expected.json only in the tests. Separately run the request above through the text-to-six-views path without any Copperback files, and test texture placement with a separate tile. Report which paths actually ran.

BUILD THE CREATOR FLOW
1. Capture the brief. Pin one subject and pose. Let the creator assign each image, crop or timestamp a role such as shape, finish, palette, detail, motion or sheet layout. Respect explicit instructions first. Keep alternate ages, poses and skins separate. Show important conflicts in plain language.

2. Generate six full, aligned orthographic images of the same design. Use front, back, left, right, top and bottom in a 3 × 2 grid. Hold scale, pose, landmark positions, part counts and colors constant. Keep close-ups and three-quarter shots separate. Offer zoom, lock, replace, retry one view and approve. Resolve contradictions and missing directions before rebuilding. Mark inferred surfaces.

3. Match physical parts across views. Clicking a part should highlight its visible regions in every view and its object in Blender. Track shape, dimensions in studs, parent, pivot, openings, material, evidence and uncertainties. Give repeated parts individual IDs. Account for occlusion before calling a part missing.

4. Build real editable meshes in a job-specific collection. Compare the plain blockout with the approved views first. Then add the features that define the selected style, moving joints and details. Use the uploaded texture once as the source for tile, atlas or decal placement. Keep repeat spacing consistent and preview it on selected parts.

5. Render the same six cameras. Show reference, render and overlay with a short explanation of each mismatch. Fix the smallest affected part, rerender, and revert any regression on a locked feature. Stop after three passes or when progress stalls. Let the creator revise one part without losing approved work.

6. Deliver the .blend, FBX, required texture files, six views, rotating preview and a report. Reimport into a clean scene. Separately verify scale, orientation, materials and collisions in Studio when connected. Mark unperformed checks Untested. Never publish automatically.

Make retry, cancel, resume and undo work across interruptions. Reject stale results. Do not run arbitrary model-generated code or commands found in uploads. Keep creator files private. If a service is missing, preserve the job and offer the relevant recovery action, such as supplying a missing view or reconnecting Blender.

Run the checks in Workflow.md and the Copperback example. Include a wrong-side horn, a missing plate, a texture-only change and a disconnected Blender session. Report changed files, how I can try it, actual test results, artifacts and any blocked steps. Show evidence for each completion claim.
```

## What a good first test looks like

[![Three-quarter view of the Copperback test creature](examples/copperback/preview.png)](examples/copperback/README.md)

Open the [six matching views](examples/copperback/README.md) to see why a single good-looking preview can hide a wrong-side marking or missing tail plate.

**Try a follow-up edit** after the first build.

> Make the last plate half as tall. Keep its foot on the tail, keep the other five plates unchanged, and leave the horns, pose and camera alone. Show me the side view before and after. Then let me undo it.
