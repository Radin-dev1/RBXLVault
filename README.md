# RBXLVault

Feature plans and prompts for Buildwind, an AI Roblox game maker.

## 3D Model Maker

**[Copy the implementation prompt into Claude](3D-Model-Maker/Claude-Prompt.md)** with the Buildwind app project open. The vault contains the feature plan, [workflow](3D-Model-Maker/Workflow.md), [prompts for each modeling step](3D-Model-Maker/Modeling-Prompts.md) and [visual guide](3D-Model-Maker/references/README.md).

A creator describes an object, adds reference images and supplies one texture. Buildwind generates six matching views, identifies the parts, builds an editable Blender model and checks it against the views before export.

| Creator action | What Buildwind shows |
| --- | --- |
| Describe the model and attach references | A brief with shape, style, size and texture choices |
| Review the design | Front, back, left, right, top and bottom views with controls to fix one view |
| Check the parts | Numbered overlays, hidden details and assumptions |
| Review the build | A rotating preview and side-by-side comparisons |
| Export | Editable Blender file, Roblox import files and a validation report |

## Try the six-view test

| Front | Right camera | Top |
| --- | --- | --- |
| ![Front](3D-Model-Maker/examples/copperback/front.png) | ![Flank diamond](3D-Model-Maker/examples/copperback/right.png) | ![Six plates](3D-Model-Maker/examples/copperback/top.png) |

[Open Copperback’s six views](3D-Model-Maker/examples/copperback/README.md) to check all six back plates, one chipped horn and a diamond on only one side. A seventh angle lets you check the finished shape from a new direction.

## What the models should look like

[![Red and gold dragon reference sheet with orthographic views, detail crops and scale](3D-Model-Maker/references/dragon-turnaround.webp)](3D-Model-Maker/references/README.md#the-six-views)

The [visual guide](3D-Model-Maker/references/README.md) includes **14 image sheets and 3 distinct videos** with notes for Blender. Try the [example requests](3D-Model-Maker/references/README.md#example-requests) for a folded owl, a pair of collectible pets, an armored dragon or a swimming hammerhead.

| [Layered feathers](3D-Model-Maker/references/README.md#faceted-owl) | [Studded pets](3D-Model-Maker/references/README.md#studded-pets) | [Armored creatures](3D-Model-Maker/references/README.md#armored-creatures) |
| --- | --- | --- |
| ![White owl](3D-Model-Maker/references/owl-folded.webp) | ![Pet growth pairs](3D-Model-Maker/references/pet-pairs-04.webp) | ![Crystal golem](3D-Model-Maker/references/crystal-golem.webp) |

[Watch the manticore, wolf and winged guardian clips](3D-Model-Maker/references/README.md#motion-and-turnarounds) to see how the parts fit from different angles.

Only the selected examples are public. Keep future creator uploads, private textures and credentials out of this repository.
