# Nodevember 2026 · Day 27 · Ghost — Snow Angel

2026-11-27 · Blender 5.3 · Geometry Nodes and Cycles · 13.75 s, 1080 × 1080

## Idea

A lateral reading of the prompt: the ghost is the trace of someone who is gone. At night, with snow falling, nobody
is there, yet boot prints walk into frame, someone invisible falls back and sweeps a snow angel, and then the snow
slowly fills it in until only its ghost is left.

**Constraint:** one heightfield h(x, y, t). No simulation, no keyframes, no image textures.

**Technique:**

- **The body** is five soft ellipses in a smooth union that touch down hips → head.
- **Each arm and leg** is a tapered, bent limb turning about its joint. The swept area is the limb at the point's own
  angle, clamped to the range reached so far, so the wings grow stroke by stroke in closed form.
- **The boot prints** are pressed in at their step times.
- **The fill** is an analytic blur:
  - edges widen as √(w² + σ²);
  - depth falls as W/√(W² + σ²);
  - fine lines fade as exp(−2π²σ²/λ²).
- **The flakes** land on the same h.

## Build notes

- The first wings were plain pies and capsules and read as geometric. The limbs became bent, tapered sweeps, the body
  a smooth union, and the reach and edges wobble.
- The walk, the fall and the sweeps are part of the clip; the fill is the second half.
- **Lighting:** a low moon behind the head (strength 3.6, azimuth 140°, 14° high) with a dim night-sky fill. It
  was picked from option sheets (streetlamp, blue hour, window, moon).
- **Snow up close:**
  - subsurface radius 6 mm, so the snow doesn't look waxy;
  - grains and glints at 3–4 mm, crumble at 2–3 cm.
  - Flakes let shadow rays through and glow faintly, because the low moon stretched their shadows into dark dashes.
- **Merging dents:** they use a 6-norm, not a chain of smooth maxima. The chain added a little height wherever all
  the dents were zero, and the whole field turned rough once the fill was complete.
- **Boot prints:**
  - A print that hasn't been pressed yet hovers (1 − p)·0.3 m above the snow, and its distance is measured in 3D.
    Before this, a thin line flashed on the border between two prints as each new one went down.
  - The dent itself uses the flat sole outline and only gets deeper with the press. The hovering distance only
    drives the pushed-up rim.
- **Readable node tree:**
  - For the tutorial, the main height group went from 520 nodes to 361, in 12 framed sections.
  - Smooth min and the d⁶ term became small groups.
  - The evaluated snow mesh and the flakes are bit-identical to the version before the clean-up.
- **The grade:**
  - a tone curve that spreads the snow's narrow band of greys;
  - a small push of the shadows towards blue;
  - a soft glow on the brightest rims;
  - a vignette that leaves the middle alone.
  - The first 1.25 s of empty snow were cut.

## Files

- `snow-angel.mp4`: the clip, 1080 × 1080, 24 fps, 13.75 s (scene frames 31–360), Cycles 128 samples, graded.
- `render.png`: frame 230, the finished angel before the fill, 160 samples, 1080 × 1080.
- `render-360.png`: frame 360, the last frame, only the ghost left, 1080 × 1080.
- `nodes/`: the node trees: `main.png` (`PA_Snow_GN`), `snow.png` (`PA_Snow Height`), `limb.png` (`PA_Limb Sweep`).
- `tutorial/`: a node-by-node walkthrough.

Rendered in Cycles on a Mac (Apple Metal) and a second PC with an RTX 4060.

## Caption

**Nodevember 2026 · Day 27 · Ghost | Snow Angel**

Nobody is there. Boot prints walk in, the snow gives way where someone falls back, invisible arms sweep the wings, and
the snow keeps falling until only the ghost is left.

One heightfield h(x, y, t): no simulation, no keyframes, no image textures.

#nodevember #nodevember2026 #b3d

## Alt text

A moonlit snowfield seen from above at night, with snow falling. Boot prints appear one by one leading up to a spot,
then the snow sinks into the shape of a person lying down, and invisible arms and legs sweep out a snow angel. As
snow keeps falling, the imprint softens and fills until only a faint ghostly outline remains.
