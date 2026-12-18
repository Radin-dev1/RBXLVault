# Map layout and level design

## Build a playable map from a prompt or sketch

Start with one sentence a player could say. “I leave the dock, find the market and choose a path up to the shrine.” Place the spawn, first decision, destination and return path on a top view. Mark elevation changes and the landmark the player can see at each decision. If a sketch shows a crossing, decide whether paths meet or one passes overhead. Record that choice.

Use one origin in studs and a consistent north arrow. For each connection store endpoints, surface height, usable width, headroom, direction and any requirement such as a key. Measure width between solid edges. For a pair of players, allow both bodies and passing space. Record the current avatar dimensions and movement settings before accepting a slope, jump or doorway.

Block out the player route first. From spawn, test whether the first objective is clear without labels. At each turn give players a recognizable clue such as a lit archway or a roof above the trees. Keep a clear movement lane when dressing the scene. Test again after adding props, lighting and collision.

## Example map • cliffside village with two paths to a shrine

This is an original layout exercise. In the table, east, north and elevation are in studs. Place the shrine steps at the court and face the entrance toward the market. Start with eight studs of clear path width as a design choice. Adjust it to the character.

| Point | East | North | Elevation | Leads to |
| --- | ---: | ---: | ---: | --- |
| Dock spawn | 0 | 0 | 0 | Market |
| Market | 0 | 24 | 0 | West bridge or east lane |
| West bridge | −24 | 40 | 2 | West lookout |
| West lookout | −24 | 64 | 4 | Court |
| East lane | 24 | 40 | 2 | East garden |
| East garden | 24 | 64 | 4 | Court |
| Court | 0 | 80 | 6 | Shrine steps |

The two branches each have about 81.7 studs of horizontal travel. The middle segments rise 2 over 24, about 8.3%. Make every connection reversible for this example. Block the bridge and the garden must still reach the court. Restore it and block the garden, then check the bridge. Blocking both must remove the planned path. A passing graph check still needs a character walk.

Give the bridge a view of the gate and frame the garden route with trees. Lock the shrine, spawn and bridge before regenerating market stalls. Save a seed per district so a stall edit cannot reshuffle the mountain.

## Dungeon with a key, locked exit and two puzzle rooms

Connect spawn → hub → bell room → key alcove. Add hub → mural room → locked exit. Make both branches return to the hub. The bell opens the alcove. The mural activates the exit, which also needs the key. Starting with neither puzzle solved, search states of the form (room, hasKey, bellSolved, muralSolved). An already visited room can have a new state after picking up an item.

Test both puzzle orders, death after collecting the key, and return after spending it. Moving the key behind its own lock should make the test fail. Store the seed, generator version and inputs. Keep gameplay connections stable when randomizing decoration. Verify reachability again after furnishing each room.
