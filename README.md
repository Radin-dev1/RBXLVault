# RBXLVault

Feature plans and prompts for Buildwind, an AI Roblox game maker.

## Buildwind feature plan

[Explore the 30 selected features](Buildwind/Feature-Plan.md) · [Copy the Buildwind prompt for Claude](Buildwind/Claude-Prompt.md)

Each feature keeps its original number and includes an example request and a check. A suggested first project combines **1 Auto Rigging**, **2 AI Animation** and **18 Playable Character Maker** to turn a model into a character you can control.

## Map and model lessons

| I want to… | Start here | Try an example |
| --- | --- | --- |
| Build a map from a brief or screenshot | [Map building](Map-Building/README.md) · [Claude prompt](Map-Building/Claude-Prompt.md) | [Check the shrine entrance](Map-Building/Shrine-Example.md) |
| Make a 3D model match a reference | [Model matching](3D-Model-Maker/Model-Trace/README.md) · [Claude prompt](3D-Model-Maker/Model-Trace/Claude-Prompt.md) | [Keep metal hoops fitted to a barrel](3D-Model-Maker/Model-Trace/Barrel-Example.md) |

[Find a lesson offline](Buildwind/Lesson-Search.md) using a request like “Make a garden path around the bridge” or “Fix the stripes on this model.” The finder can copy a lesson and a ready-to-use prompt for Claude.

## 3D Model Maker

**[Copy the implementation prompt into Claude](3D-Model-Maker/Claude-Prompt.md)** with the Buildwind app project open. The vault contains the feature plan, [workflow](3D-Model-Maker/Workflow.md), [prompts for each modeling step](3D-Model-Maker/Modeling-Prompts.md) and [visual guide](3D-Model-Maker/references/README.md).

The plan brings [Blender into Buildwind](3D-Model-Maker/Built-in-Blender.md). A creator can choose a style, approve six views, click a part to edit it and export for Roblox from one workspace. The proposed desktop installer includes Blender.

## One creature in six styles

| Stud | Low Poly | Voxel |
| --- | --- | --- |
| [![Stud Copperback](3D-Model-Maker/examples/styles/stud.png)](3D-Model-Maker/examples/styles/stud.png) | [![Low Poly Copperback](3D-Model-Maker/examples/styles/low-poly.png)](3D-Model-Maker/examples/styles/low-poly.png) | [![Voxel Copperback](3D-Model-Maker/examples/styles/voxel.png)](3D-Model-Maker/examples/styles/voxel.png) |

| Smooth | Classic Blocky | Armored |
| --- | --- | --- |
| [![Smooth Copperback](3D-Model-Maker/examples/styles/smooth.png)](3D-Model-Maker/examples/styles/smooth.png) | [![Classic Blocky Copperback](3D-Model-Maker/examples/styles/blocky.png)](3D-Model-Maker/examples/styles/blocky.png) | [![Armored Copperback](3D-Model-Maker/examples/styles/armored.png)](3D-Model-Maker/examples/styles/armored.png) |

[See all 148 textured parts from six angles](3D-Model-Maker/examples/stud/README.md) or [explore the six styles](3D-Model-Maker/Styles.md) to see how the same eight-stud creature changes. Try “Make a Low Poly version and keep studs on every part.” The original stays editable.

## Creator workflow

| Creator action | What Buildwind shows |
| --- | --- |
| Describe the model and attach references | A brief with shape, style, size and texture choices |
| Choose a style and detail level | Six presets, reference matching and per-part overrides |
| Review the design | Front, back, left, right, top and bottom views with controls to fix one view |
| Check the parts | Numbered overlays, hidden details and assumptions |
| Edit the build | Interactive viewport, part selection, chat edits, undo and version comparison |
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
