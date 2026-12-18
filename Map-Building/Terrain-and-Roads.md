# Terrain and roads

## Paint a stream while protecting a bridge

1. Read the edit region, nearby terrain heights, protected model IDs and bridge supports. Save a restorable copy of terrain materials and occupancy in the affected cells, including the falloff edge. Save object transforms separately.
2. Draw the proposed bed and banks on a top view. Subtract bridge abutments, piers, roads, building pads and locked landscaping with a safety margin. Let water pass through the open span when requested. If the exclusions split the water path, re-route within the editable area or flag the obstruction.
3. For a brush with weight w between 0 and 1, blend old height toward the target by w. Apply the protection mask last, after smoothing. Snap edits to the actual terrain grid. Where a boundary cell could damage a protected area, preserve it.
4. Compare edited cells, a ring outside the edit and every protected footprint with the original. Inspect the waterline under the deck. Walk both bridge approaches. Undo only the recorded changes, preserving newer unrelated edits such as a bench moved elsewhere.

## Connect roads, slopes and cliff paths

Give each road a centerline with planned surface elevations and a usable cross section. At each segment compute horizontal run from the two plan coordinates and grade as rise divided by run. Treat zero run as a vertical transition. Check local steep spots and turns as well as the average.

For a road that climbs too quickly, lengthen the path with a switchback, add landings or choose a different entrance height. Sample across the width to catch one edge floating over a bank. Test the inside of corners with the actual player or vehicle. At a bridge, align walking surfaces across the seam and inspect rail clearance.

## Blend a building into uneven ground

Reserve the entrances and stair landing before grading a foundation pad. Cut into the high side, support the exposed low side and blend the outer rim into existing terrain. Use a retaining wall where the slope is abrupt. Avoid two surfaces at the same height competing to render. Inspect the rear, the downhill corner and the threshold in player view.

Use elevation and materials to guide movement. Put grass and small stones outside the clear corridor. Keep trees off the line of sight between the spawn and its first landmark. Repeat the route at ground level after decoration.
