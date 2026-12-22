# Combat in the round

Open **index.html** in this folder after downloading the repository. The ring rotation control rotates all overhead plans together, keeping the camera and performers in the same relative positions. The illustrations remain fixed.

| Plate | What to trace |
| --- | --- |
| [01 · Proportions](01-proportions.png) | Neutral front and back landmarks, muscle groups and height in head units |
| [02 · Hip throw](02-hip-throw.png) | The change of facing in the clinch, planted feet and the arc of the airborne pelvis |
| [03 · Wind pulse](03-wind-pulse.png) | An off-axis step, hand release, recoil and staggered landing in an original fantasy finish |
| [04 · Curves](04-curves.png) | Side-view Bézier controls and frame spacing for the pelvis and wrist |

## Using the studies

For anatomy and surface deformation, start with the [detailed studies](../anatomy/README.md). Use the neutral figure here as a schematic scale example. Take limb lengths from your own rig. Track contact in world space before adding camera movement. Pin the part of the foot touching the mat and allow the heel to turn when the forefoot carries the pivot. A contact bar indicates visible support. It does not quantify pressure.

The blue rim mark supplies a fixed direction across the ring plans. Each camera icon looks toward the two figures. Its sight lines indicate framing targets. For a stage with a radius of four meters, multiply map coordinates by 4/82 to get meters. In a Y-up engine, map the plan onto X and Z and choose a consistent forward direction.

[Motion data](motion.json) contains six proposed shots per study and two example motion curves. For each curve, normalize elapsed time between the first and last frames to get u. Use the time function in the file to get t, then evaluate the four points as a cubic Bézier. The plotted dots sample this path at 24 fps. Use the numbers to block in a side view. Depth is a separate decision.

These are stylized animation studies. The hip throw uses an AI-generated pose board and schematic overlays. Joint positions, proportional landmarks, muscle roles and contacts are approximate. The camera and motion data are proposed design values. The sheets do not supply measured athlete biomechanics.
