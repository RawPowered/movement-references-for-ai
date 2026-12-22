# Movement references for animation

## Friendly interactions

[Browse six full-body images and pose guides](social/README.md) or [download the ZIP](https://github.com/RawPowered/movement-references-for-ai/raw/refs/heads/main/downloads/friendly-interactions.zip). Open **social/index.html** to trace either person's arms and legs across a handshake, shared pose or playful shoulder bump. The AI-generated PNGs are unmarked.

## Martial arts

45 photorealistic PNG sheets cover 15 movements and studies. Each sheet contains eight frames. Read left to right across the top row, then the bottom row.

[Download the collection as a ZIP](https://github.com/RawPowered/movement-references-for-ai/archive/refs/heads/main.zip). Extract the folder and open **index.html** in a browser. Keep the PNGs beside it. No installation or server is needed.

Use the arrow keys to step through poses and the space bar to play or pause. Select **Footwork** for a closer look at ground contact or **All 8** for the entire sequence.

## Fighting anatomy

- [Download the complete anatomy set](https://github.com/RawPowered/movement-references-for-ai/raw/refs/heads/main/downloads/fighting-anatomy.zip) (44.5 MB) — six annotated studies, clean pose images, 19 anatomy illustrations and the offline viewer.
- [Download the clean poses only](https://github.com/RawPowered/movement-references-for-ai/raw/refs/heads/main/downloads/clean-combat-poses.zip) (11.5 MB) — six PNGs without arrows or labels.

[Six large anatomy plates and clean pose images](anatomy/README.md) cover the hip throw, palm push, foot contact and finger closure. Open **anatomy/index.html** to step through the poses or hide the guides. [Start here for AI inputs](reference-policy.json). Keep the target rig’s proportions and use the clean files for silhouette and motion.

## Combat in the round

[Open the four illustrated studies](arena/README.md) for muscle landmarks, a hip throw, a fantasy palm release and motion curves. The separate **arena/index.html** viewer includes rotating camera maps.

## Image index

These AI-generated poses are visual references. Independently generated views can differ in stance, anatomy and contact timing. The three footwork studies have separate timing. For the side kick, check the landing study before keying the supporting foot in frame 7.

| Movement | View 1 | View 2 | View 3 |
|---|---|---|---|
| Rear leg front kick | [Profile](front-kick-0.png) | [Front oblique](front-kick-1.png) | [Rear oblique](front-kick-2.png) |
| Rear leg side kick | [Side oblique](side-kick-0.png) | [Front oblique](side-kick-1.png) | [Rear oblique](side-kick-2.png) |
| Rear roundhouse kick | [Side oblique](roundhouse-0.png) | [Footwork study](roundhouse-1-detail.png) | [Rear oblique](roundhouse-2.png) |
| Spinning back kick | [Side oblique](spinning-back-0.png) | [Front oblique](spinning-back-1.png) | [Rear oblique](spinning-back-2.png) |
| Left jab | [Side oblique](jab-0.png) | [Front](jab-1.png) | [Rear oblique](jab-2.png) |
| Right cross | [Side oblique](cross-0.png) | [Front oblique](cross-1.png) | [Rear oblique](cross-2.png) |
| Lead hook | [Footwork study](hook-0-detail.png) | [Front oblique](hook-1.png) | [Rear oblique](hook-2.png) |
| Rear uppercut | [Profile](uppercut-0.png) | [Front oblique](uppercut-1.png) | [Footwork study](uppercut-2-detail.png) |
| High block | [Profile](block-0.png) | [Front](block-1.png) | [Rear oblique](block-2.png) |
| Lead hand parry | [Side oblique](parry-0.png) | [Front oblique](parry-1.png) | [Rear oblique](parry-2.png) |
| Rear side slip | [Side oblique](slip-0.png) | [Front](slip-1.png) | [Rear oblique](slip-2.png) |
| Duck under | [Profile](duck-0.png) | [Front](duck-1.png) | [Rear oblique](duck-2.png) |
| Bob and weave | [Side oblique](weave-0.png) | [Front](weave-1.png) | [Rear oblique](weave-2.png) |
| Bare right hand forming a closed martial arts fist | [Palm](fist-0.png) | [Thumb side](fist-1.png) | [Oblique](fist-2.png) |
| Kick recovery and landing, full body | [Profile](landing-0.png) | [Front](landing-1.png) | [Rear oblique](landing-2.png) |

## Programmatic access

[manifest.json](manifest.json) lists the filenames, intended phases and frame rectangles used by the gallery. Each rectangle is an array of four values in the order **x, y, width, height**. Coordinates start at the top left. Multiply x and width by the PNG width and y and height by its height to obtain pixels.
