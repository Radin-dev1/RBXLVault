# Roblox map playtest

## Check player routes and collision

Start with the real avatar and movement settings. Walk from spawn to each mandatory objective and back. Test ordinary walking before jumping, then try corners at speed. Test with the camera pointed away from the destination as well as toward it. Run again after a respawn. For multiplayer lanes, try passing another character at the narrowest point.

Record start, destination, route, character, result and evidence. If the map promises two routes, close each in a temporary test and try the other. A graph search checks connectivity. Only a Studio playtest checks how a player actually moves.

## Fix a stuck doorway, staircase or camera

| Symptom | Inspect | Smallest useful repair |
| --- | --- | --- |
| Open door stops movement | Invisible collision or a solid wall behind the leaf | Split the wall collision around the opening and retest both states |
| Character catches on stairs | First riser, last tread and handrail edges | Align landings or fit a continuous collision ramp under the treads |
| Camera clips through a ceiling | Headroom under the upper floor and inside turns | Enlarge the stair opening or move the obstruction |
| Bridge looks connected but drops players | Gap, collision settings and surface height | Join the walking surfaces and retest both directions |
| Player cannot find the next objective | Ground-level view from the last choice | Shift one obstruction or make the landmark more distinct |

Save the exact failing position before repairing it. Replay from that position. If the local fix works, run the whole route again. Keep decorative collision intentional. A checkpoint should never respawn a player inside a wall.

## Verify a regional edit and undo

Compare IDs, transforms and terrain outside the selected region with the saved state. Test protected objects and player routes that cross the boundary. Restore the edited region in a test copy and verify an unrelated change survives. Check performance from the busiest viewpoint and compare with the same view before decoration.

Return one result per check with **Passed**, **Failed**, **Untested** or **Blocked**. Include the failing location and what remains to try. If only the reference and Blender scene are available, leave Studio movement and performance untested.
