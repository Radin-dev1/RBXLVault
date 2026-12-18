# Barrel example

## A shared curve for staves, hoops and lids

The supplied Trace Build notes describe one oak barrel photographed slightly from above. They record 26 vertical boards, called staves, and six metal hoops. Use these numbers only for this example. Count the seams in several horizontal bands on a new reference.

Define height H, belly radius Rb, end radius Re and exponent p. With the center at z = 0 and the ends at ±H/2, use `r(z) = Rb − (Rb − Re) × |2z/H|^p`. The example uses H = 0.95, Rb = 0.429, Re = 0.3625 and p = 1.5 in source units. At the center the radius is 0.429. At either end it is 0.3625. At a quarter of the height from the center it is about 0.4055.

Build all staves from this shared curve. Place the hoop centers at measured fractions of H. Sample the radius at both edges of each hoop and add the intended thickness. Recess the heads and keep them editable. A change to the profile must update every dependent band and rim.

## Troubleshoot a curved prop

| Symptom | What to change |
| --- | --- |
| Ends too wide but overall height looked right | Refit end and belly radii together, then check the projected ellipse and aspect again |
| Shoulders too full | Compare row widths near both ends before tuning p |
| Staves look ribbed in shaded views | Smooth curved faces only and keep side faces and caps flat |
| Metal looks brown | Sample the metal separately using medians per channel |
| Bands jump at wood seams | Give each ring a continuous wrap independent of stave UVs |
| Lid becomes a smear | Use a matching material for the poorly observed area and label it inferred |

The source notes report 14 accepted changes, two reversions and front IoU of 0.9898 for their job. The archive contains scripts and notes, with no original barrel photo or paired final render. Those numbers are the author's reported result. A new run must measure its own images.
