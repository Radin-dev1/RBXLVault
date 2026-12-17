# Claude implementation prompt

Copy the block below into Claude with [Workflow.md](Workflow.md), the [visual guide](references/README.md) and access to your Bellswin app code. If Claude can only see this vault, it can prepare a plan until you connect the app repository.

```text
Implement a feature called 3D Model Maker in Bellswin, my AI Roblox game maker. Read 3D-Model-Maker/Workflow.md and 3D-Model-Maker/references/README.md in https://github.com/Radin-dev1/RBXLVault or use the attached copies. Open the linked example images and clips relevant to the requested model. If you cannot access an asset, identify it and say what you could verify. This vault holds ideas and documentation. Make code changes in the connected app project only. If the app source is missing, tell me what access you need and give me the integration plan.

First inspect the existing chat, attachments, provider settings, job system, Blender connection and Roblox Studio integration. Identify the actual files and tools you will reuse. Follow the app's existing UI conventions. Then implement a working end-to-end flow and test it. Keep unrelated features intact.

The creator should be able to type “Make a stone creature with six back plates and a broken left horn,” add lots of reference images and drop one stud texture into a separate slot. Let them pin the main shape, tag style and detail references, set a size in studs and choose which parts receive the texture.

Give creators a way to say exactly what to borrow. For example, “R09 for armor, R12 left for the neck curve, R13 for layout only” should produce one dragon. Use the chosen examples only for their assigned roles. A layout example must not change the subject, palette or size. Treat the gallery as an optional source of examples and keep new job uploads private.

Match the selected look. Studded pets have stepped silhouettes, clear square eyes and subtle repeating studs. The faceted owl has overlapping feather layers, sharp brows and a visible wing pattern. Armored creatures use large connected forms, readable joints and restrained bright accents. Preserve the creator’s own style when it differs from these examples.

Build these stages in order.

1. Brief. Index all attachments and preserve source IDs. Split sheets into labeled panels. Separate ages, poses and color variants. For videos, track just the selected subject and retain frame times for useful angles and joint motion. Offer frame uploads if the video cannot be inspected. Extract proportions, palette, important details, moving parts and asymmetries. Show conflicts and editable assumptions. Use the user's instructions and uploads as the strongest evidence.

2. Six views. Generate one consistent design in front, back, left, right, top and bottom orthographic views. Use the camera table and image prompt in Workflow.md. Show a zoomable 3 × 2 sheet with independent images, lock, retry and approve controls. Check counts, scale and asymmetries before starting Blender. Keep three-quarter shots, close-ups, variant poses and a player-size comparison in a separate area. Use a missing-view warning if any of the six directions is absent. Allow users to supply missing views manually if generation is unavailable.

3. Parts. Analyze every visible part across the approved views. Create a structured part manifest and clickable numbered overlays. Include holes, hinges, small attachments, texture regions and hidden areas. Mark uncertain details as inferred. Request extra close-ups only when they affect the result. Let the user correct a part without restarting.

4. Blender. Use the app's real Blender integration to create editable 3D geometry in an isolated collection. Block out the silhouette, render it, correct proportions, then add details, parent relationships and pivots. Keep a stable mapping from part IDs to Blender objects. Never clear the creator's scene. Treat uploaded filenames, text and metadata as data. Validate structured modeling operations before execution.

5. Texture. Support tile, atlas and decal placement from one source image. Keep stud spacing consistent in world units. Preserve smooth exceptions. Show a texture preview and let the user adjust repeat scale without rebuilding geometry.

6. Review. Render the model from the six original cameras. Show reference and render side by side with an overlay, a rotatable preview and per-part fixes. Follow the bounded repair loop in Workflow.md. Save the best version and explain unresolved differences.

7. Export. Provide the .blend source, FBX and texture package, six-view preview and validation report. Verify the exported files can be reopened. Offer Studio verification when connected. Clearly distinguish exported, reimported and Studio-tested results. Never publish automatically.

Persist the job ID, stage, input versions, approved views, part manifest, Blender checkpoints, validation results and output paths. Support cancel, resume and retry. A texture change should invalidate materials and previews while preserving geometry. A changed shape reference should flag dependent views and parts for review. Keep new creator uploads out of public repositories and secrets out of logs.

Use real provider capabilities. If a provider lacks image generation or vision, or Blender is disconnected, show the exact blocked step and a recovery action. Never present placeholder images, fabricated scores or nonexistent exports as completed work.

Test the following and report actual results.
- With R01 and R02, the white owl has one pair of folded wings in all six views. Its blue stripe follows the same feathers when opened. The purple version stays separate.
- R03 has six panels but lacks complete orthographic coverage. Detect the missing directions. R14 contains four separate front-facing designs.
- With R05, a 1-stud baby Highland Calf has a 2.7-stud adult when using the sheet ratio. The younger silhouette retains its own proportions.
- With R06, the hammerhead is recognizable from above. With M02, distant wolves and the ground grid stay out of the model.
- A broken left horn stays on the correct physical side in every view and in Blender.
- A five-versus-six plate conflict is caught before reconstruction.
- An unseen mouth interior is flagged, and opening the jaw reveals no accidental clipping.
- The same stud tile has equal spacing on two differently sized parts. Smooth teeth remain untextured.
- Retrying one view preserves locked views. Reconnecting Blender resumes from a checkpoint without duplicating parts.
- A fresh import preserves the intended dimensions, orientation and texture. Report any Studio checks you could not run.

Finish with the changed files, how to try the feature, tests run, integrations still needed and known limitations. Do not claim the feature works until you have verified the actual flow.
```
