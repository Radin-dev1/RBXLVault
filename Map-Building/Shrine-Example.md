# Shrine reconstruction example

## From a single temple screenshot to editable geometry

The supplied Building Expert example has a 677 × 569 reference. In the saved Blender scene, 24 meshes form five groups. Base holds the slab and step stone. Deck holds the floor, skirt, stairs and railings. Hall holds columns, four walls, supports and a plaque. Roof holds the lower and upper shells, rafters, bells, ridge, ornaments, trim and gables. Gate has a separate frame and roof. This makes a roof correction possible without touching the stairs.

The screenshot shows the front and part of one side. The back wall, far roof face and hidden connections are a reconstruction. Inspect a rear three-quarter view before using the structure in a map. Keep the original file unchanged.

## Camera check in Blender

For this example only, the saved camera has horizontal fit, a 36 mm sensor, a lens of about 56.10 mm and a principal point of approximately (359.24, 315.00) at the original crop. At the reference resolution, the projected origin is (314.44, 477.20) pixels. The source marks (314.4, 477.2).

| Front post from left | Source x in pixels | Projected x in pixels |
| --- | ---: | ---: |
| 1 | 135.0 | 134.51 |
| 2 | 213.0 | 213.92 |
| 3 | 330.5 | 331.39 |
| 4 | 420.5 | 420.06 |

These values were checked using the saved camera and mesh centers at y = −1.221 and z = 2 in Blender. Horizontal RMS error is about 0.72 pixels over four fitted points. This checks the camera setup on known landmarks. The rest of the image and hidden geometry need their own checks.

## A matching doorway can still block the player

The deck mesh is 7.592 source units wide. For an example deck target of 30.368 studs, the scale is 4 studs per source unit. The 1.86-unit stair tread then spans 7.44 studs before accounting for obstructions. Measure actual clear width between rails and keep the last riser level with the floor.

In the provided scene all 12 short rays across the entrance hit `Wall_Front`. To reproduce, cast in +Y from y = −2 for two units at x = −0.835, −0.385 and 0.065, each at z = 0.85, 1.30, 1.90 and 2.15. This is evidence of a closed surface in Blender. It does not determine Roblox collision behavior.

For a scenic landmark, leave the entrance closed and route players to the court. For a quest inside the hall, make a copy, open a passage in the wall, separate the door leaf and move its pivot to the hinge. Check the floor, lintel and overhead camera clearance. Test entry, exit and door closure in Studio. Keep this change labeled as a gameplay adaptation.
