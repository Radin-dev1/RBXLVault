# Built-in Blender for Buildwind

[Claude prompt](Claude-Prompt.md) · [Style gallery](Styles.md) · [Workflow](Workflow.md)

**Creator goal** — Open Model Maker, build a model, click a part, change it, undo and export without leaving Buildwind. The desktop installer includes Blender. Creators never need to install Blender separately, pick an executable, start a server, connect an add-on or switch windows.

This is a proposed desktop integration. Buildwind draws the editor and runs the bundled Blender engine in the background. The full Blender interface remains optional for artists who open the exported `.blend`.

## What the creator sees

| Area | Controls | What happens |
| --- | --- | --- |
| Top bar | Style cards, Detail, Generate, Versions, Compare, Export | Show the active version and any unsaved edit. Allow cancellation during a build. |
| Left | Brief, reference roles, one texture, six-view grid and parts | Select a part in a view or the list. Highlight every visible match and its 3D object. |
| Center | Orbit, zoom, pan, focus, isolate, wireframe, solid, textured, orthographic views | Use the actual model. Hold the camera fixed when switching versions. Offer a reference overlay. |
| Right | Move, rotate, scale, pivot, mirror, bevel, color, UV scale, locks | Show dimensions in studs. Preview a drag instantly and commit one undoable change on release. |
| Below the viewport | Chat with selected parts, Undo, Redo and status | “Shorten this plate by half” uses the current selection. Show what changed and which checks ran. |

Keep the last good model visible during an edit. Label speculative edits **Preview**. Replace them with the Blender result only after validation. Show real milestones such as **Building shapes**, **Applying texture** and **Checking views**. Avoid timed progress that implies success.

## How a build works

1. **Prepare.** Resolve the pinned Blender binary and trusted worker from the signed app bundle. Verify the manifest, architecture, executable hash and version. Run a small background save and reopen test on first use and after upgrades. Use private app configuration, scripts and temp directories. Leave the creator's Blender settings and open scenes alone.
2. **Plan.** Store a validated job document in a new private directory. Include the project, version, input revision, style settings, approved part inventory, locks and requested operations. Resolve every asset ID through the project store. The AI proposes data. Only the bundled worker implements Blender operations.
3. **Run.** Start a local child process with a fixed argument list. Give it only the necessary files, no provider keys and no network access. Limit job size, time, memory, mesh density and subdivision. Use OS isolation where available. Disable script auto-execution as one precaution. Reject embedded scripts, arbitrary paths, shell strings and unsupported operations.
4. **Build.** Start from the last accepted checkpoint or an empty job collection. Block out the model, check the six cameras and apply the selected style and material assignments. For Stud, map one packed image to every mesh face, including generated bevels and new parts. Validate the evaluated geometry after each edit. Save an editable `.blend` and a lightweight `.glb` for the viewport. Map preview nodes back to stable part IDs. Keep a selection map if the preview merges surfaces.
5. **Verify and commit.** Write candidate files to a temporary revision. Validate file integrity, object IDs, dimensions, locks, attachments and camera renders. Commit atomically only if the project's active job, version and input revision still match. Store the last accepted revision for undo. Discard late or canceled output.
6. **Export.** Use a copy for triangulation, baking and export. Deliver the editable source, FBX, required textures, six renders, a rotating preview and validation report. Reimport the FBX into a clean scene. Record Studio checks separately. Never publish to Roblox automatically.

### Example worker launch

Illustrative argument order for the app developer. Resolve absolute paths inside the installed bundle and job directory. Pass each argument separately without a shell. The creator never types a command.

```text
<bundled-blender> --background --factory-startup --disable-autoexec --python-exit-code 1 --python <bundled-worker.py> -- <validated-job.json>
```

### Example edit

Select the last plate in the Low Poly version and say “Make this half as tall.” Resolve the selection before submitting the edit. Check that the base attachment exists and that the part's shape is editable.

```json
{
  "projectId": "copperback",
  "versionId": "v2",
  "baseRevision": 7,
  "styleId": "low-poly",
  "operations": [
    {
      "op": "scalePart",
      "partId": "plate_06",
      "space": "local",
      "factor": [1, 1, 0.5],
      "anchor": "base"
    }
  ]
}
```

Keep the anchor fixed in world space. Compare all six renders, verify the new height against revision 7 and compare the other five plates and horns with their saved transforms. On success, revision 8 contains the changed mesh, viewport preview and report. Undo restores revision 7. Any pending result for revision 8 is invalid after undo.

## Recovery and packaging

- **Cancel or crash.** Stop only this job's process, discard its temporary files and keep the last good checkpoint. Retry from the failed stage with the same part IDs. If disk space runs out, show the required space before retrying.
- **Missing or damaged engine.** Offer **Repair Blender** from packaged files or a verified Buildwind update. Keep the project and any existing preview. Never run a random executable from the system path or silently switch to cloud processing.
- **Offline.** Open existing projects, edit, render and export locally. Identify any missing remote AI step and preserve the draft. Let the creator supply the six views or part data manually.
- **Browser-only project.** Verify the actual deployment target first. If there is no desktop host, use the same editor and job format with an isolated Buildwind-managed Blender service only when available and authorized. Explain where files go before upload. Report local bundling as unavailable on that target. Never require the creator to set up a bridge.
- **Release.** Pin and test a build per supported platform. Include the applicable license texts and notices, provide matching Blender source including any modifications, and ship the Blender Python worker with source under compatible terms. Review the distribution and integration against the [Blender license](https://www.blender.org/about/license/) and [FAQ](https://www.blender.org/support/faq/). Check the [command-line options](https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html) for the bundled release.

## Acceptance tests

| Trial | Evidence to capture |
| --- | --- |
| Install on a clean desktop with no Blender on PATH. Disconnect the network and load the Copperback fixture with saved part data. | Display the bundled engine version, editable model, six local renders and working export. No extra window, login or setup prompt. |
| Click a plate, change its height in chat, undo, redo and reopen. | The selected part ID survives. The base stays fixed and the previous version remains intact. |
| Change Stud to Low Poly and compare. | Synchronized cameras show new facets. The original tile assignment and editable source still open separately. |
| Cancel during export, simulate a worker crash and then retry. | The app stays usable. The old export remains readable. There are no duplicated parts or orphan workers. |
| Submit an unknown operation, a locked-part edit and a stale result. | Reject all three before replacing any accepted file. |
| Remove the bundled executable in a test installation. | Repair recovers the pinned version. An unrelated Blender installation and its settings stay untouched. |

Record **Passed**, **Failed**, **Blocked** or **Untested** for each trial. A successful local Blender render by itself proves only that rendering step.
