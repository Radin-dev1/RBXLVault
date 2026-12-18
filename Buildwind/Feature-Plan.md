# Buildwind feature plan

[Vault](../README.md) · [Prompt for Claude](Claude-Prompt.md) · [3D Model Maker](../3D-Model-Maker/Workflow.md)

These **30 planned features** keep their original selection numbers. Use the IDs to request a feature or combine several in one task. The gaps are intentional.

## A first playable example

> Rig my four-legged pet, give it a walk and a run, then let me control it through an obstacle course.

Try **1, 2 and 18** together. Start with an existing model. Let the creator review the skeleton, scrub the animations and enter a test session. Follow the pet through a doorway, jump onto a platform and respawn. Check that the feet land naturally and the camera follows again after respawn.

For a Stud model, keep [the same texture on every part](../3D-Model-Maker/examples/stud/README.md) while it moves. The [motion gallery](../3D-Model-Maker/references/README.md#motion-and-turnarounds) gives examples of joint placement and silhouette. A still render alone cannot demonstrate a working rig.

## Characters and assets

| ID | Feature | Try saying | What to build and verify |
| --- | --- | --- | --- |
| 1 | **Auto Rigging** | “Rig this four-legged pet and let me adjust its knees.” | Detect the spine, limbs and tail. Preview joints and let the creator correct them. Bend each joint and verify that paws, armor and markings follow the intended bones. |
| 2 | **AI Animation** | “Make the pet idle, walk, run and pounce.” | Create editable clips on the selected rig. Check planted feet, loop seams and transitions. Show contact frames and allow a single paw to be corrected. |
| 7 | **Style Memory** | “Use this project's Stud finish for every new model.” | Save the approved palette, material rules, texture reference and scale per project. Reopen and create another model. Verify full Stud coverage and no settings leaking into another project. |
| 18 | **Playable Character Maker** | “Let me play as my rigged pet.” | Connect movement, jumping, camera, collisions, animation and respawn to the rig. Check walking through a doorway, landing on a platform and respawning without duplicate controllers. |
| 30 | **Sketch to 3D** | “Turn this drawing into a studded treasure chest with a hinged lid.” | Trace the main forms, ask for the missing depth when needed and propose six aligned views. Build editable meshes in Blender and test the lid pivot and clearance. |
| 31 | **AI Material Maker** | “Make a tileable blue stone texture for these walls.” | Preview the material on different sizes and across a corner. Check seams and physical spacing. Keep the creator’s original texture available for restoration. |
| 35 | **Asset Remixing** | “Combine this lantern’s frame with this crystal’s shape.” | Assign each reference a role and preserve locked features. Preview an original, editable result. Change the crystal and verify that the frame and attachment point stay fixed. |

## Maps and buildings

Use the [map lessons](../Map-Building/README.md) for layout, camera matching and player tests. For props inside a map, use the [3D matching guide](../3D-Model-Maker/Model-Trace/README.md).

| ID | Feature | Try saying | What to build and verify |
| --- | --- | --- | --- |
| 5 | **Map Generator** | “Build a cliffside village with a market and two paths to the summit.” | Preview the layout before placing terrain, buildings and props. Both paths must reach the summit. Regenerating the market must leave locked buildings intact. |
| 16 | **Screenshot to Map** | “Use this screenshot to reconstruct the layout of a plaza.” | Let the creator mark a scale reference. Rebuild visible landmarks as editable objects, flag hidden areas and overlay a matching camera view to check alignment. |
| 17 | **AI Terrain Brush** | “Paint a shallow stream here and leave the bridge alone.” | Show a brush mask and let the creator describe the terrain. Compare the before and after region. Outside terrain and protected objects must be unchanged. |
| 23 | **Smart Building Generator** | “Make a furnished two-story bakery with a working front door.” | Generate rooms, openings, furniture and doors as editable groups. Verify a playable character can enter, reach the upstairs room and leave. |
| 24 | **Destruction Engine** | “Make these crates break into pieces and reset after ten seconds.” | Restrict breakage to tagged objects. Limit debris and restore the original state. Repeat the test and check for leftover fragments or duplicated rewards. |
| 27 | **Procedural Dungeon Maker** | “Make a dungeon with a key, a locked exit and two puzzle rooms.” | Generate from a saved seed. Check that the key is reachable before its lock and that a route to the exit exists. The same seed and settings must recreate the layout. |

## Gameplay and interfaces

| ID | Feature | Try saying | What to build and verify |
| --- | --- | --- | --- |
| 8 | **Video to Game Mechanics** | “Use this clip to build a double jump with a short pause at the top.” | Mark the input, takeoff, second jump and landing times. Separate observations from guesses. Build an editable original mechanic and compare its timing against the clip. |
| 10 | **UI Generator** | “Build a shop that works on phones and computers.” | Create editable screens and connect actions to the project’s shop logic. Test buying, insufficient funds, closing and reopening with touch and mouse. |
| 13 | **Game Systems** | “Add coins, a pet inventory and a quest that rewards one egg.” | Connect reusable currency, inventory, quests, saving and optional trading. Test rejoining and duplicate reward requests. One completed quest must pay out once. |
| 32 | **Visual Script Builder** | “Connect this button to a door that closes after five seconds.” | Show event, condition, action and timer nodes with editable values. Trace an activation and test repeated clicks. Report missing links before running. |

## Effects, sound and presentation

| ID | Feature | Try saying | What to build and verify |
| --- | --- | --- | --- |
| 9 | **VFX Generator** | “Add a burst of ice when the pet lands.” | Attach editable effects to the landing event. Trigger once per landing, follow the contact point and clear particles after their lifetime. Include a lighter version. |
| 19 | **AI Cutscene Director** | “Show the tower, reveal the entrance, then give me control.” | Build an editable shot timeline with cameras, dialogue and animation cues. Both skipping and finishing must return the camera and controls to the player. |
| 20 | **Sound Generator** | “Give the pet different footsteps on wood and stone.” | Generate or import original sound variations and connect them to surface type and foot contacts. Switching terrain must switch sounds. Standing still must stop them. |
| 21 | **Thumbnail Studio** | “Frame my character leaping over the actual village.” | Use the current map and character in a temporary camera setup. Export the chosen composition and verify that the playable camera, pose and scene remain unchanged. |
| 28 | **AI Music Composer** | “Write a calm village theme that gets faster during a chase.” | Create original looping music with game-state transitions. Test repeated state changes for gaps and overlapping tracks. Include volume and mute controls. |

## Testing and performance

| ID | Feature | Try saying | What to build and verify |
| --- | --- | --- | --- |
| 6 | **AI Playtesting** | “Try to finish the tutorial and tell me where you get stuck.” | Run an objective in a test copy. Report steps, expected result, observed result and evidence. A suggested fix must pass the original test before it counts as verified. |
| 11 | **AI Optimization** | “Find what makes the market slow when it fills up.” | Measure a repeatable scene before and after each proposed change. Report frame time, memory and object counts. Reject changes that break behavior or locked visuals. |
| 22 | **Game Balancing AI** | “Estimate how long it takes to earn the first upgrade.” | Simulate different player behaviors with visible assumptions. Show the spread of completion times and compare price changes without applying them to the live economy. |
| 29 | **Multiplayer Simulator** | “Have two test players try to collect the same coin at once.” | Run separate test clients against the same test server when available. Check both views and the server record. Only one player should receive the coin. Label simulated-only tests clearly. |
| 33 | **Game Analytics AI** | “Where do players leave the tutorial?” | Use authorized, aggregated gameplay events. Show stage counts, date range, denominators and data gaps. Distinguish observed drop-off from proposed explanations and keep test sessions separate. |

## Editing and collaboration

| ID | Feature | Try saying | What to build and verify |
| --- | --- | --- | --- |
| 12 | **Live Editing** | “Move just this stall two studs left.” | Resolve the selected object by ID, preview the move and apply it as one undoable edit. A second stall with the same name must stay in place. |
| 14 | **Version History** | “Restore the old village but keep my new shop UI.” | Compare saved revisions, preview affected objects and restore a selection with its dependencies. Reopening the project should preserve the restored village and the newer UI. |
| 15 | **Multiple AI Agents** | “Have the builder and scripter work on the shop together.” | Give specialists a shared brief and separate proposed edits. Detect overlapping changes, resolve conflicts and run an integration test before applying the combined change. |

## Two more tests that combine features

- **A working bakery** uses 23, 10, 13 and 29. Place a shop inside the bakery. Give it one loaf in stock. Have two test players buy it simultaneously. Verify that one purchase succeeds, one player pays and both clients show the same remaining stock.
- **A reversible map edit** uses 16, 17, 12 and 14. Reconstruct a plaza, paint a stream and move a bench. Restore the terrain while keeping the bench in its new location. Compare the saved revision after reopening.

## Evidence for each feature

Record the feature ID, input, project revision, expected result, observed result and a supporting file, measurement or test log. Use **Passed**, **Failed**, **Blocked** or **Untested** for each check. Keep generated previews, Blender checks, Studio playtests and live analytics distinct. All entries above describe planned work.
