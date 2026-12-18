# Screenshot to map

## Match a cropped screenshot or photo to a Blender camera

Keep the original width, height and crop. Record pixels from the top left, with y down. Mark ground contacts at near and far corners, stair feet, post centers, eave ends and ridge ends. Use a labeled zoom grid on a working copy. Label a few **unused** landmarks for checking the fit. Mask UI and decorations that hide edges.

Group parallel lines by their real direction. A pair of curb edges or a row of rafter ends can be more reliable than a silhouette. Fit each vanishing point from several lines, then join the two horizontal vanishing points to locate the horizon. When a grid is visible, use its crossing as the origin only if the axes are identified. Check verticals for tilt. With an orthographic sketch, use a measured plan and explicit heights instead of inventing a perspective lens.

## Solve perspective, scale and depth

For a square-pixel pinhole image with zero skew, orthogonal vanishing points U and V and principal point C satisfy `f² = −(U−C)·(V−C)`. Use pixels throughout. For a level camera the principal point lies on the horizon. A crop can move it away from the image center. Two vanishing points alone cannot recover every camera parameter. Use known intrinsics, more directions, a measured rectangle or another view. A negative f² means the assumptions need checking.

Fix one measured distance for scale. Fit camera and structure together using reprojection error and constraints such as a shared stair and facade center. Remove unconstrained parameters. Without a known distance, label the scale provisional. Never copy the shrine's camera height or lens into a different job.

For Blender with horizontal sensor fit, square pixels and a 36 mm sensor, set lens to `36 f / W`, horizontal shift to `(W/2 − cx)/W` and vertical shift to `(cy − H/2)/W`. Keep the view level only if supported by the image. Match the original resolution before making a square preview.

## Reconstruct a plaza from a screenshot using separate planes

Intersect a pixel's world ray O + tD with a known plane through A with normal N. Compute `t = dot(A−O,N) / dot(D,N)`. Reject near-parallel rays and points behind the camera. Put street corners on the road plane, elevated landings on their own planes and window tops on the facade plane. Projecting every point onto the ground would push upper floors into the distance.

Create a landmark list with pixel, plane, world point, confidence and evidence. Trace a route through those points in plan view. Keep unseen streets, wall thickness and rear rooms editable and marked as inferred. When a second photo arrives, solve its own camera against shared corners before changing the layout.

## Compare the render with an edge overlay

Render light clay at source resolution. Compare the reference, render, half-opacity blend and reference edges in magenta over the render. Enlarge problem crops. If everything drifts together, check crop offset and camera first. If errors grow with depth, check focal length and ground planes. If only a roof corner drifts, adjust its local profile. Keep camera settings fixed during local repairs.

Record point count, fit versus held-out errors and worst landmark. For a clear small reference, about two pixels RMS is a useful starting target. Adapt it to resolution and uncertainty. A low error on fitted points cannot prove the hidden side. Inspect the rear and the player view separately.
