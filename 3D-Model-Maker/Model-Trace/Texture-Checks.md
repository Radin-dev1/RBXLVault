# Texture checks

## Stud texture on every part and every face

When Stud is selected, use the actual supplied or approved stud image as the repeating source. Preserve the requested colors and use consistent tile size in studs. Give every renderable polygon a valid material and UV mapping. Check the backs of plates, cutouts, bevels, feet, eyes, claws, horn tips and undersides. Small faces still need the source mapping even when they show only a fraction of a tile.

Compare the set of all renderable face IDs against those with a working texture path and nonzero UV area. Verify tint, visible repeats, aspect and spacing against a known length. A material slot alone cannot prove that the image reaches a face. Inspect the six angles and close-ups after export and after reimport. For skinned models, test bent joints. Keep other styles independent of the stud treatment.

## Compare stripe colors, band positions and accent details

Sample matching regions inside each material, away from edges, bright highlights and cast shadows. Take the median of red, green and blue independently. Record the color space and lighting. For a palette match, measure the nearest ΔE76 in Lab for dominant reference colors. A small accent can disappear from a global palette, so check it as a separate region. If no color qualifies, explicitly mark the global result unavailable.

Use a centerline or several strips to record band boundaries as fractions of object height. Check the edges around the sides too. A belt can have the correct color and be one row too low. For matched lighting and registered surfaces report median and high-percentile pixel differences inside the shared mask. Do not infer base color from a shadow.

## Avoid stretched photo textures, seams and bleeding

Use the creator's texture according to its assigned role. For an explicitly requested photo projection from a suitable source, project from the solved camera and pad foreground edges before sampling. Separate materials such as iron and wood into regions. Keep the single input and pack any derived regions in the agreed texture output. Use neutral lighting for checking a photograph that contains its own shadows.

At grazing angles a few pixels can cover an entire side. Replace poorly seen repeating panels with a whole, better-observed panel or an inferred material. Use a continuous UV strip for a belt or hoop crossing several panels. Reuse a scalar brightness adjustment when needed to preserve hue. Inspect the side, rear, top and bottom as well as the original photo angle. Mark the unseen source X and the chosen reconstruction I.
