# Find a Buildwind lesson

1. Open [Lesson-Finder.html](Lesson-Finder.html), download the raw file and open it in a browser. It works offline.
2. Describe the task. Try “My player gets stuck on the stairs” or “The metal rings no longer fit my barrel.”
3. Choose a suggested lesson and press **Copy for Claude**. Paste the resulting request and guidance into Claude with the relevant references. If clipboard access is unavailable, the text appears for manual copying.

The finder includes six map lessons and four model lessons. For multi-part tasks, use the [map guide](../Map-Building/README.md) and [model guide](../3D-Model-Maker/Model-Trace/README.md) together. You can also use the two Claude prompts directly.

## How the suggestions work

The [80 labeled examples](lesson-examples.jsonl) each pair a request with a lesson path relative to the vault root. The finder learns a weighted word profile for each lesson using TF-IDF and a normalized average of eight example vectors. It ranks matches by cosine similarity. Unrecognized words add no evidence. A request with no matches leaves the full lesson list available.

This is a small offline topic selector. It has no connection to a running Buildwind app. Changing a Markdown lesson or an example file does not automatically rebuild the embedded copy. Use the current notes in this vault for later revisions.

## Checks on this version

| Check | Result | Scope |
| --- | --- | --- |
| Buildwind local search | Expected lesson first on 22 of 22 requests | Isolated folder containing both lesson sets, using the project's Markdown chunker and MiniSearch configuration. Headings were refined on these requests. |
| Offline finder | Expected lesson first on 21 of the same 22 requests, second on one | A photo stretch request also matched the reference camera lesson. The texture lesson was second. |
| Reference geometry | Four front post centers within one pixel horizontally | [Shrine camera check](../Map-Building/Shrine-Example.md) |
| Silhouette comparison | All six like-for-like outlines overlap by at least 99.9%. A front-to-side mismatch scores 49.51%. | [Copperback check](../3D-Model-Maker/Model-Trace/README.md) |

These checks cover example lookups and geometry. No end-to-end Buildwind session or Roblox playtest was run.

The finder includes adapted material from [Building Expert](../Map-Building/LICENSE.txt) and [Trace Build](../3D-Model-Maker/Model-Trace/LICENSE.txt). Both MIT notices are also embedded in the HTML source.
