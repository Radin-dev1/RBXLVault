# Buildwind 3D Model Maker · Visual guide

[Vault](../../README.md) · [Claude prompt](../Claude-Prompt.md) · [Modeling workflow](../Workflow.md) · [Six style previews](../Styles.md) · [Example requests](#example-requests)

**Start with one subject, one pose and one finish.** A sheet can show the same creature at different ages, from several angles, or with new armor. Pick the panel that defines the shape. Assign the remaining panels a specific job, such as showing how a wing attaches or how a stripe wraps around a fin.

| To make this kind of model | Open these examples | Check first |
| --- | --- | --- |
| A creature from a turnaround | [Dragon sheet](#the-six-views) | The pose and the outline agree from every side |
| A bird with layered feathers | [Owl](#faceted-owl) | The brow, feather tips and wing stripe read at game size |
| A studded collectible | [Ice dragon and pet pairs](#studded-pets) | The face and a species-specific feature survive at baby size |
| A swimming pet | [Aquarium](#aquarium) | The animal is recognizable from above |
| A boss or armored creature | [Dragons, leviathan and golem](#armored-creatures) | Heavy shapes, clear joints and a few bright accents |
| Variants of one character | [Ape lineup](#character-variants) | Each variant has its own silhouette and palette |
| A model that needs to move | [Three video examples](#motion-and-turnarounds) | Parts stay attached and have clearance to move |

## The six views

Open the [Copperback test sheet](../examples/copperback/README.md) for a complete set of six aligned views with known dimensions. The dragon below shows how to add three-quarter shots, close-ups and a player comparison.

![Red and gold dragon with matching angles, detail crops and a player scale marker](dragon-turnaround.webp)

**R13 · Dragon turnaround.** Use this sheet for its coverage. It shows a side view, two three-quarter views, top and underside, detail crops and a scale comparison. Buildwind needs **both** straight side views. Generate the missing side using the same pose. Mark anything the uploads leave hidden as inferred.

| Front | Back | Left |
| --- | --- | --- |
| Set the chest width, eye spacing and distance between the feet. | Check where the wings meet the spine and how the tail leaves the pelvis. | Trace the forehead, jaw hinge, neck curve, belly and tail taper. |
| **Right** | **Top** | **Bottom** |
| Verify the opposite flank, far claws and any one-sided markings. | Measure the wing span, shoulder width and tail path. | Check the belly plates, feet, wing undersides and gaps between limbs. |

Keep a single scale across this 3 × 2 grid. Add three-quarter views, head, wing and tail close-ups, and a player-size comparison **outside** the grid. Keep labels, backdrop colors, black outlines and the player silhouette out of the exported mesh unless the creator asks for them. The “×1.5” tag alone does not establish a size in studs.

### Worked example for Blender

Start with the red dragon's chest, hips and head. Place all four feet before detailing the claws. Curve the neck into the chest, then extend a tapering tail from the hips. Compare the plain silhouette to all six views before adding gold trim.

| Part group | Build in Blender | Check from another angle |
| --- | --- | --- |
| Head and jaw | Make a muzzle with a separate lower jaw, horn bases and brow wedges. Set a jaw pivot near the rear of the mouth. | The front view keeps the eyes clear. The side view keeps an open gap between the teeth when the jaw moves. |
| Wings | Give each wing a shoulder pivot, a thick leading edge, tapered ribs and a connected membrane between them. | The top view checks span. The rear view checks the two attachments. The bottom view checks for missing surfaces. |
| Belly and back | Fit overlapping gold plates to the chest and neck curve. Space dorsal spikes individually along the spine. | Check where the plates stop under the chin and where the spikes diminish toward the tip. |
| Legs and tail | Keep the paws weight-bearing. Set separate joint centers and taper the tail in sections. | Rotate the tail away from the rear feet. Check that the claws meet the floor and the tail clears both ankles. |

Turn off highlights and view the model as a solid silhouette. The horns, wing tips, four legs and tapered tail should still be readable across the views. Then restore color and inspect the belly, membrane edges and claws at gameplay distance.

## Faceted owl

| [R01 · Folded wings, face and feet](owl-folded.webp) | [R02 · Wings spread, front and rear](owl-spread.webp) |
| --- | --- |
| ![White owl with folded wings, a face crop, talons and a separate violet colorway](owl-folded.webp) | ![White owl showing the blue markings on spread and folded wings](owl-spread.webp) |

- **Face.** Two swept tufts frame a sharp V-shaped brow. A small cyan diamond sits above the dark hooked beak. Keep a black rim, cyan iris, dark pupil and tiny catchlight visible under the brow.
- **Feathers.** Build a simple body under staggered rows of pointed, overlapping pieces. Use short pieces on the cheeks, broader ones on the chest and longer ones along the wing and tail. Let the tips change the outline. Leave the white facets smooth by default.
- **Pose.** Use the folded pose for all six views if that is the selected pose. Use the spread sheet to locate the shoulder and trace the cobalt zigzag from root to flight feathers. Test the spread on the same pair of wings. The purple owl with gold eyes is a separate color option.
- **Feet.** Break the leg feathers into smaller layers above the toes. Give the dark claws curved tips and visible gaps. Check the feet against the close-up before reducing detail.

## Studded pets

![Blue block-built dragon with a long stepped tail, shoulder fans and different head poses](ice-dragon.webp)

**R03 · Ice dragon.** Build a long low body, four short legs with white toes, a raised neck and a tapering stepped tail. Use fan shapes at both shoulders and the tail tip. Carry the pale ridge along the back, with cyan belly bands and short whiskers framing the square muzzle. The lowered head shows neck motion. Six panels here include repeated angles and pose changes, so count the distinct directions before using them for reconstruction.

| [R04 · Candy Catch sheet 09](pet-pairs-09.webp) | [R05 · Candy Catch sheet 04](pet-pairs-04.webp) |
| --- | --- |
| ![Twelve baby and adult pairs including Rex, Rosy Maple Moth and Stormcrown Wyvern](pet-pairs-09.webp) | ![Twelve baby and adult pairs including Frog, Frunny, Gummy Slime and Highland Calf](pet-pairs-04.webp) |

**Growth.** Keep the baby’s head large relative to its body. Give it shorter limbs, fewer steps in the silhouette and a strong identifying feature. Adults can carry more plates, feathers or articulated joints. Keep the eye colors, face spacing style and key markings recognizable. Preserve the shared ground line when comparing heights.

<details>
<summary>All 24 height examples from the sheets</summary>

These are adult height divided by baby height for these examples. If a baby Rex is 1.5 studs high, the pictured ratio gives a 5.1-stud adult. Use a creator-specified height when provided.

| Sheet 09 | Adult / baby | Sheet 04 | Adult / baby |
| --- | ---: | --- | ---: |
| Rex | 3.4× | Frog | 2.2× |
| Rosy Maple Moth | 2.0× | Frunny | 2.2× |
| Sabertooth | 2.2× | Golden Dragon King | 3.5× |
| Sea Otter | 2.0× | Goose | 2.4× |
| Snow Puff Dragon | 3.5× | Guinea Pig | 2.2× |
| Songbird | 2.0× | Gummy Slime | 3.3× |
| Squirrel | 2.0× | Hamster | 2.0× |
| Stormcrown Wyvern | 3.5× | Harbor Seal Pup | 2.8× |
| Sugar Glider | 2.0× | Hedgehog | 2.0× |
| Teacup Dragon | 3.5× | Hen | 2.0× |
| The Dawnkeeper | 3.4× | Highland Calf | 2.7× |
| The Star-Eater | 3.4× | Holland Lop | 2.0× |

</details>

**Surface.** Step the outline with actual geometry. In Stud style, apply the same image to every part, including eye highlights, blush, tiny teeth and thin whiskers. Scale down the pattern on small features. Check the face close up and at gameplay distance.

## Aquarium

| [R06 · Rays and sharks](rays-and-sharks.webp) | [R07 · Reef creatures](reef-creatures.webp) |
| --- | --- |
| ![Stingray, reef shark and hammerhead shown as babies, adults and from above](rays-and-sharks.webp) | ![Pufferfish, lionfish and sea turtle shown as babies, adults and from above](reef-creatures.webp) |

Start with the view a player will see looking down into the water. Then use the side to set thickness. In the top view, hide the color and identify the species using these clues.

| Subject | What should survive in silhouette | Detail to inspect |
| --- | --- | --- |
| Stingray | A wide kite with a long, thin tail | Cyan spots sit above a light belly rim. |
| Reef shark | A narrow body, paired fins and a forked tail | Leave room for the little gill marks behind the eyes. |
| Hammerhead | A T-shaped head spanning the front | Eyes sit at opposite ends of the crossbar. |
| Pufferfish | An inflated, stepped ball with short spikes | Raised pink lips project beyond the face. |
| Lionfish | A fan of separated fin rays | Red and cream bands continue across the fan. |
| Sea turtle | A domed shell with four projecting flippers | Gold seams divide the shell into brown plates. |

![Three fish with blue side banding, clownfish stripes and tang markings seen from above and at two sizes](fish-patterns.webp)

**R08 · Fish patterns.** Each row is one fish. Trace the cyan band around the long blue fish, the orange fish’s black-edged white bands and the dark sweep on the blue tang with yellow fins. A stripe can be a color region on a continuous surface. A fin changes the outline and needs depth. Check the pattern from above for broken seams.

## Armored creatures

![Two interpretations of a fire dragon with swept horns, tall wings and a burning tail tip](fire-dragon-comparison.webp)

**R12 · Fire dragon comparison.** For a detailed result, use the left image to judge the flowing neck, weight of the chest, tapering horns and pointed wing edges. The right image shows how to divide the shape into simple blocks. Decide which finish the creator wants. For the detailed version, keep the arch of the neck, build continuous membrane panels between the ribs and broaden the feet until the weight feels supported. Check the model with the flame and glow disabled.

| [R09 · Rune dragon](rune-dragon.webp) | [R10 · Mechanical leviathan](mechanical-leviathan.webp) | [R11 · Crystal golem](crystal-golem.webp) |
| --- | --- | --- |
| ![Charcoal dragon with violet horns, blade tail, jaws and spiral shoulder markings](rune-dragon.webp) | ![Navy mechanical sea creature with cyan seams on a circular stand](mechanical-leviathan.webp) | ![Brown stone golem with green shoulder crystals and an ivory skull and ribs](crystal-golem.webp) |
| Layer the cheek armor around the bright eye slit. Separate the fanged jaws. Place the forehead gem between swept horns. Follow the segmented tail up to its blade. Keep the spiral glyphs on the armor as color detail. | Give the snout a broad hinge, carry cyan seams down the dark hull and balance the upturned flukes against the head. The stand, splash and light effects are optional separate elements. | Set the shoulder width and hanging arm length first. Build the skull and raised rib cage over the torso. Place uneven crystal clusters, hanging vines and dark fingers separately. Omit Blender’s grid, axes, origin and rig guides. |

In all three, reserve the strongest contrast for the face and a few key details. If the creator chooses Stud, map the one tile across the whole creature, including stone, armor, gems and markings. Keep sharp gem facets, readable markings and openings around moving joints. A repeated screen capture adds no new view evidence.

## Character variants

![Four front-facing ape designs with different crowns, faces, colors and body masses](ape-variants.webp)

**R14 · Ape lineup.** Anchor the family with a strong brow, short muzzle, square eyes, large hands and gem or leaf clusters. From left to right, the lime crest, gold crown, red-and-cyan face and heavy orange shoulders distinguish four designs. Pick one column before reconstructing. All four pictures face forward. Mark the back, profile and underside as inferred until another reference confirms them.

## Motion and turnarounds

Select a preview to open its MP4. Use the raw link to download the clip if GitHub shows a file page. Times are approximate.

| [M01 · Manticore](manticore.mp4?raw=true) | [M02 · Wolf](wolf.mp4?raw=true) | [M03 · Winged guardian](winged-guardian.mp4?raw=true) |
| --- | --- | --- |
| [![Armored manticore with a layered mane, gold wing edges and curled tail](manticore.jpg)](manticore.mp4) | [![Faceted ice wolf with cyan neck crystals and a heavy tail](wolf.jpg)](wolf.mp4) | [![White and gold winged figure with a ring halo and long staff](winged-guardian.jpg)](winged-guardian.mp4) |
| 28.18 s · 1424 × 752 | 24.30 s · 1280 × 676 | 13.67 s · 1440 × 892 |
| **0 s** shows mane layers around the face. **5.7 s** reveals the circular shoulder emblem and wing root. **16.9 s** exposes the curved tail and rear armor. | **4.9 s** shows leg spacing and the tail profile. **9.7 s** shows the tapered muzzle and ears. **14.6 s** reveals the stud scale, cyan crystals and claws. | **2.7 s** shows the halo, staff and wing span. **5.5 s** shows the thickness in profile. **8.2 s** exposes the feather rows and rear attachment. |

When a clip is supplied, track the chosen subject. Save timecodes for useful angles and close-ups. Separate camera movement from joint movement. Ignore the other wolves in the distance. An oblique frame can confirm a connection, but measuring depth from it directly can distort the model.

Test a manticore turn for shoulder and wing clearance, a wolf stride for paw contact and a wing sweep for clearance around the staff and halo. Use these as checks on part placement. Only produce animation when requested.

The two manticore uploads [roblox_manticore_start_stop_turn(1).mp4](manticore.mp4) and [roblox_manticore_start_stop_turn (1).mp4](manticore.mp4) are identical and share one file. M02 is the original wolf clip. M03 is a full-length 30 fps copy of the larger 120 fps CleanShot recording. The three stills are frames from the clips.

## Example requests

**Folded owl**

> Build a white storm owl 4 studs tall. Use R01 for shape and face, R02 for wing markings. Show folded wings in all six views. Keep the cyan eyes, forehead diamond and hooked charcoal beak. Use overlapping faceted feathers. Make one additional spread-wing preview from the same model. Leave the purple colorway out.

**Baby and adult pets**

> Make a baby Highland Calf 1 stud tall and an adult 2.7 studs tall. Use the bottom-middle pair in R05. Keep the orange fringe, dark hooves and cream horns. Give the baby a larger head relative to its body and fewer fur steps. Apply my stud tile to both animals from horns to hooves. Show one six-view sheet per age and a shared scale comparison.

**Armored dragon**

> Build a charcoal mountain dragon 12 studs long, nose to tail. Use R09 for armor and the blade tail, R12 left for the curve of the neck, and R13 for sheet layout only. Keep violet markings, a separate jaw and two swept horns. Show the six views first. Include a jaw close-up and flag any hidden teeth you had to infer. Tile my texture on the large armor panels and leave the eyes and runes smooth.

**Swimming pet**

> Build a 5-stud-long baby hammerhead from the bottom row of R06. Preserve the wide head, eyes at the tips and pale underside. Use R08 for the size of the eye highlights. Show the top silhouette before adding the stud texture, then check that both eyes are visible from the front.
