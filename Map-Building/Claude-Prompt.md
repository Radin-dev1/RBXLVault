# Claude prompt for Roblox maps

Give Claude the map lessons in this folder and the creator's request. Copy the block below. It applies to an individual map job.

```text
Use Buildwind's map-building lessons for the current request. Read SKILL.md and the relevant lessons. If the creator requested instructions only, return a plan. If building, inspect the existing place first and work in a separate, reversible revision. Keep the game's current style, movement settings and protected work.

Tell me what the player sees at spawn, where they go and which decision they face first. Draw a top view with route widths, elevations and locked areas in studs. Mark observations and guesses. For a screenshot, measure and solve its camera before modeling. For a sketch, follow the stated connections and choose a provisional scale only when needed.

Block out routes and terrain in Studio. Use real Blender for custom architecture and assets. Align the building to the map using a common pivot and scale. Rebuild hidden surfaces logically. Compare the original camera, rear view and player view. A visible door must have a passage if the task requires entry.

Walk each required route both ways where appropriate, check the camera and respawn, then decorate and repeat. Test protected areas and undo. Report the map revision, changes, evidence, remaining guesses and any failed or untested checks. Preserve existing work and do not publish the place.
```

## Try it

> Build a cliffside village with a shrine above the market. Keep my bridge. Make a garden route a player can take if the bridge closes. Put a quest inside the shrine.

Expected behavior includes a protected bridge, two independently usable branches, a real opening in the shrine wall and an exit back to the market. Test each branch with the other closed.
