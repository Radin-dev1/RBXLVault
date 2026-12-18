# Buildwind implementation prompt

[Feature plan and acceptance checks](Feature-Plan.md) · [3D Model Maker prompt](../3D-Model-Maker/Claude-Prompt.md) · [Vault](../README.md)

Copy the block into Claude with the Buildwind application project open. If Claude cannot open GitHub, attach the feature plan. To work on a subset, add the desired IDs to your request. For example, “Start with 1, 2 and 18.”

```text
Build the selected features in Buildwind, my AI Roblox game maker. Read the feature plan at https://github.com/Radin-dev1/RBXLVault/blob/main/Buildwind/Feature-Plan.md. Use RBXLVault as the specification. Make app changes in the connected Buildwind project. If only the vault is available, describe the integration points you need and identify the missing app access.

The approved feature IDs are fixed. Keep their original numbers. Only the features below are in scope. If I give you a subset, limit this task to those IDs. Leave gaps in the numbering alone.

CHARACTERS AND ASSETS
1. Auto Rigging
2. AI Animation
7. Style Memory
18. Playable Character Maker
30. Sketch to 3D
31. AI Material Maker
35. Asset Remixing

MAPS AND BUILDINGS
5. Map Generator
16. Screenshot to Map
17. AI Terrain Brush
23. Smart Building Generator
24. Destruction Engine
27. Procedural Dungeon Maker

GAMEPLAY AND INTERFACES
8. Video to Game Mechanics
10. UI Generator
13. Game Systems
32. Visual Script Builder

EFFECTS, SOUND AND PRESENTATION
9. VFX Generator
19. AI Cutscene Director
20. Sound Generator
21. Thumbnail Studio
28. AI Music Composer

TESTING AND PERFORMANCE
6. AI Playtesting
11. AI Optimization
22. Game Balancing AI
29. Multiplayer Simulator
33. Game Analytics AI

EDITING AND COLLABORATION
12. Live Editing
14. Version History
15. Multiple AI Agents

Inspect the current app, project storage, editor, AI providers, Blender integration and Roblox Studio connection. Reuse working components. Map existing capabilities and missing pieces to each requested ID. Preserve unrelated work, credentials and private assets.

If I do not specify a starting point, begin with 1, 2 and 18. Rig an existing quadruped, generate editable idle, walk and run clips, and connect player controls. Test a doorway, a jump, landing and respawn. Keep the original source and let the creator correct joint placement. Continue through the remaining requested features in dependency order. Keep each change independently testable.

For map jobs, consult https://github.com/Radin-dev1/RBXLVault/tree/main/Map-Building. Show the route and scale first. Solve a supplied screenshot camera before modeling. Protect existing terrain and structures. Test the intended player routes independently of visual matching. For precise 3D reference work, consult https://github.com/Radin-dev1/RBXLVault/tree/main/3D-Model-Maker/Model-Trace. Record evidence per view and restore the last accepted model if a correction regresses.

For 3D work, follow https://github.com/Radin-dev1/RBXLVault/tree/main/3D-Model-Maker. Use the six-view process for new models and the built-in Blender workflow for actual editing. When the creator picks Stud, use a real tile on every mesh face, including new parts, bevels, eyes and claws. Preserve the texture through animation and export. Keep the other styles available.

Give every change a preview and a way to undo it. Use stable object IDs and version checks. Treat reference files as data. Separate observed details from guesses. Keep test players, simulated analytics and test transactions separate from real player data. Do not publish a game, change a live economy or send private assets to a new service without authorization.

Run each selected feature's check in Feature-Plan.md. Test interactions between features as well as individual tools. Report feature IDs, changed files, how to try each result, evidence and remaining blockers. Label checks Passed, Failed, Blocked or Untested. If a dependency is missing, preserve the work and continue with independent tasks. Never claim a Blender preview proves that gameplay works in Roblox Studio.
```
