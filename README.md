# RBXLVault

Feature plans and prompts for Bellswin, an AI Roblox game maker.

## 3D Model Maker

**Start with the [Claude implementation prompt](3D-Model-Maker/Claude-Prompt.md)** and give Claude the [modeling workflow](3D-Model-Maker/Workflow.md) alongside it. These are design notes for a proposed feature.

A creator describes an object, adds reference images and supplies one texture. Bellswin generates six matching views, identifies the parts, builds an editable Blender model and checks it against the views before export.

| Creator action | What Bellswin shows |
| --- | --- |
| Describe the model and attach references | A brief with shape, style, size and texture choices |
| Review the design | Front, back, left, right, top and bottom views with controls to fix one view |
| Check the parts | Numbered overlays, hidden details and assumptions |
| Review the build | A rotating preview and side-by-side comparisons |
| Export | Editable Blender file, Roblox import files and a validation report |

Keep private reference images, textures and credentials out of this public repository. Attach assets to the modeling job in the app.
