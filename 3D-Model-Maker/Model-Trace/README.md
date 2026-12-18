# Buildwind model matching

[Use the Claude prompt](Claude-Prompt.md) · [Choose a lesson](SKILL.md) · [Try the barrel](Barrel-Example.md)

Build a real model, compare each change with the references and restore the last good revision when a correction makes the result worse.

1. [Choose reference views](Reference-Views.md) and separate observed features from inferred ones.
2. [Compare and repair](Compare-and-Repair.md) each section in Blender, then verify the result in Studio.
3. [Inspect textures](Texture-Checks.md) for missing studs, stretched UVs and misplaced bands.

## Six-view outline test

We compared the original Copperback renders with the Stud version using the supplied silhouette checker. Both sets have transparent backgrounds. Each mask was centered and uniformly scaled to fit a 256 × 256 comparison area.

| View | Outline overlap (IoU) | Absolute aspect error |
| --- | ---: | ---: |
| Front | 0.9990 | 0% |
| Back | 0.9990 | 0% |
| Left | 0.9995 | 0% |
| Right | 0.9993 | 0% |
| Top | 0.9993 | 0% |
| Bottom | 0.9993 | 0% |
| Deliberate mismatch, front vs right | 0.4951 | 85.52% |

This checks that changing the finish preserved the outline. It says nothing about whether a particular face received studs. Use a per-face inspection for that. The deliberately wrong view should fail the precision thresholds.

Adapted from Trace Build by 1rct3ryx under its [MIT license](LICENSE.txt). The barrel figures are from the supplied example. The Copperback comparisons were measured separately for this guide.
