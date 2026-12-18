# Blender buildings

## Reconstruct editable architecture from a reference

Use a separate Blender scene or working copy. Inspect unsaved work first. Give the new collection a job ID and rebuild only owned objects. Use subcollections for foundation, deck, walls, openings, structure, roof and details. Keep a shared footprint, floor levels, corner posts, bay widths, stairs, roof span and overhang in one parameter set.

Start with the mass visible against the sky. Build floor slabs and wall bays around actual openings. Use local wall coordinates for a rotated facade. Use oriented beams between endpoints, tapered posts and closed shells for thick curved surfaces. Add edge loops where the profile changes. Weld only intended seams. Inspect normals, corners, undersides and hidden rear walls from another angle. Label inferred details.

## Shape a curved roof, rafters and upturned eaves

Measure center, quarter and end heights. For a concave roof from eave to ridge, begin with a straight slope and subtract `sag × sin(πt)` for t from 0 to 1. For corner lift, measure distance into the upturned section, clamp its fraction u to 0–1 and add `lift × u²`. Match both endpoints before tuning the middle. Use these profiles only when the reference supports them.

Give the underside its own shallower profile if the rafter ends show a flat band. Join roof panels along the hip diagonal, cut the corner rafters to that line and close exposed edges. Place structural brackets before trim, then lattice, signs and ornaments. Reuse repeated bays. Check their rhythm from street level. A square clay and wireframe preview can reveal hidden gaps after the camera match.

## Design a house with a working door, rooms and stairs

Choose which rooms players can enter. Measure the project's character and camera needs. Make a doorway from two jambs and a lintel. Keep the door leaf separate, with its pivot on the hinge. Reserve space for the door swing, a player approaching from either side and a landing that furniture cannot occupy. Test the open and closed states separately.

For a two-story bakery, block out street → shop → service stair → upper room → return. Cut the floor opening over the stair before decorating. Divide total rise by an integer riser count and finish exactly at the upper floor. Test the low point under the landing and the turn past the counter. Keep narrow trim out of walking collision. Give a closed decorative door no quest marker.

## Transfer scale and style into Roblox Studio

Choose a known length L in Blender units and a target S in studs. Multiply offsets from the shared pivot by S/L. For a source with Z up and front −Y, one right-handed mapping is (x,y,z) → (x,z,−y), which faces +Z in Studio. Rotate the whole group to the intended street direction. Respect any axis conversion already applied by the importer. Check a known width, the floor and a second non-collinear landmark after import.

Keep custom meshes editable in the saved .blend file. Separate moving parts from static architecture and use simple collision shapes around openings. For Stud style use the project's real tile on every visible part and every face, including undersides, trim, newly cut edges and moving leaves. Check tile density after scaling. For Low Poly preserve clean planes and the requested materials. Inspect from the route before spending detail on a distant roof.
