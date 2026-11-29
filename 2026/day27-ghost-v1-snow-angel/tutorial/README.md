# How one heightfield makes a snow angel without anyone lying in it

*A node-by-node walkthrough of Nodevember 2026 · Day 27 · Ghost (v1 · Snow Angel)*

The clip is a moonlit snowfield at night, seen from above, with snow falling. Nobody is there. Boot prints appear
one by one, walking up into frame; the walker stops and turns round. Then the snow caves in where someone falls
back, hips first, and invisible arms and legs sweep three times, pushing out the wings of a snow angel. After a
moment of stillness the snow keeps falling: the prints soften first, then the wings, until only a faint ghost of
the figure is left. The scene runs 15 s (360 frames at 24 fps). The posted clip starts 1.25 s in (frame 31), so it
is 13.75 s long; every time in this tutorial is the scene's time, counted from frame 1.

There is no body, no boot and no simulation. The whole snowfield is **one grid moved up and down by one formula**,
the height h(x, y, t). The figure is a set of 2D signed distance fields (SDFs) that switch on at their own times; the
falling snow is a closed-form blur of the same field; and the flakes fall towards the same h. There are no
keyframes and no image textures, so any frame can be rendered on its own.

![Storyboard of eight frames: empty snow with flakes; a single boot print at the bottom; prints leading up to two side-by-side prints; a dark dent of hips and legs; a snow angel with half-open wings; the full angel with wings and leg fans; the angel softened and filling; only a faint ghost of the figure left](images/storyboard.jpg)

| File | What it is |
|---|---|
| `snow-angel.mp4` | the clip: 1080 × 1080, 24 fps, frames 31–360 (13.75 s), Cycles 128 samples, graded |
| `render.png` | frame 230 (the finished angel, before the fill) at 1080 × 1080, 160 samples, graded |
| `render-360.png` | frame 360, the last frame: only the ghost is left, 1080 × 1080, graded |
| `nodes/` | the node trees full size: `main.png` (`PA_Snow_GN`), `snow.png` (`PA_Snow Height`), `limb.png` (`PA_Limb Sweep`) |
| `post.md` | idea, build notes, caption and alt text |

The `.blend` and the Python script that builds it are not published. In the scene, the object **PA_Snow** carries
the Geometry Nodes tree `PA_Snow_GN`. Almost all the work happens in the node group `PA_Snow Height`, which is
called twice: once for the snowfield and once for the flakes. Every node, label and number you need is in the
screenshots and the text. It was built in Blender 5.3.

---

## The one idea

> **The angel is the union of every pose the body passed through.** A limb that sweeps from its rest angle to its
> widest angle so far covers a pie slice around its joint. For any point on the snow, the nearest pose in that
> slice is the limb at the point's own angle, clamped to the range swept so far. So the distance to everything the
> arm has ever touched is a short formula, and the wing grows stroke by stroke without any memory of past frames.

Everything else is bookkeeping around that idea:

- **When does each part go down?** Each part has a start time and a 0.22 s press (a smoothstep). Before it
  starts, its SDF is pushed 1 m outside, so it makes neither a dent nor a berm (sections 3, 4, 6). The boot prints
  do the same job with soles that hover until they land (sections 7, 8).
- **How deep, and how wide?** Every part becomes a dent through one helper, `PA_Dent`. All the dents merge into the
  deepest one (section 10); all the outlines merge into one SDF that throws up a berm of snow around the figure
  (section 11).
- **How does the new snow fill it?** Not by adding layers. A blur of width σ widens every edge to √(e² + σ²) and
  leaves a dent of width W with W / √(W² + σ²) of its depth. So narrow boot prints fill first and the broad wings
  last, all from one number, `blur σ` (sections 1, 9, 10, 11).

![Top view of the angel at two moments. Left, at 5.6 s: the grey body, blue arms raised high and legs spread, and a light blue pie slice behind each limb with an orange dashed edge. Right, at 9.3 s: the limbs back at rest along the body, and the full wings and leg fans swept out around them](images/angel-sdf.png)

The figure above was drawn from the same formulas outside Blender, without the noise. The light blue area is the
swept SDF below zero; the dark blue limbs are the "now" pose; the grey body is five ellipses.

### How to read the screenshots

- Each coloured frame is one section, numbered like the headings below (`1 · Crumbly, lumpy snow`). Inside the
  helper groups the frames are lettered (`a · Strokes done`).
- Each section has its own picture. Wires that come in from another section enter through a **Group Input** socket
  named after what they carry (for example `blur σ`, or `sweep clock › Now`, the Now output of the node labelled
  `sweep clock`). Wires that leave go out through a **Group Output**.
- Most of the tree is plain Math nodes, so the important ones carry labels. The text quotes labels in code style.
  An unlabelled Multiply by a strange number is usually 1 / something: 0.690 is 1 / 1.45 (one stroke), 1.176 is
  1 / 0.85 (hips to head), 125.66 is 2π / 0.05 (sweep lines 5 cm apart).
- Distances are in metres, angles in radians, times in seconds. Click any screenshot for full size.

---

## 0 · The map

![The node group PA_Snow Height: twelve frames in four rows: lumpy snow, body outline, the fall, sweep clock and arms; sweep lines, legs, boot print points; soles in 3D, print dent and tread, deepest dent; union and berm, height](images/nodes-snow.png)

![Flow diagram: lumpy snow feeds the body outline and the print points; body outline → the fall → clock and arms → sweep lines → deepest dent; the fall and the clock feed the legs; print points → soles in 3D → print dent → deepest dent; the legs feed the deepest dent and the union; deepest dent and union feed the height](images/pipeline.png)

`PA_Snow Height` takes four inputs, X, Y, Time and Fill, and returns Height and Press.

| # | Section | Nodes | Job |
|---|---|---|---|
| 1 | Crumbly, lumpy snow | 39 | warp x and y with noise; `blur σ` from Fill; uneven press |
| 2 | Body outline: five soft ellipses | 9 | hips, waist, shoulders, neck, head in a smooth union |
| 3 | The fall: hips first | 36 | touch-down time from hips to head; the body dent |
| 4 | Sweep clock and arms | 29 | the stroke clock; both arms swept and now; their dents |
| 5 | Sweep lines | 37 | fine ripples the hands scrape into the wings |
| 6 | Legs | 28 | both legs swept and now; their dents |
| 7 | Boot prints: one point per step | 34 | 14 print points; which print is nearest; its press |
| 8 | Soles in 3D: hovering until pressed | 27 | sole shapes that float until their step; the sole SDF for the berm |
| 9 | Print dent and tread | 21 | the sole outline on the snow; the print dent and its tread |
| 10 | Deepest dent, then the fill | 19 | merge the ten dents; how much the new snow leaves |
| 11 | Union SDF and the pushed-up berm | 33 | merge the ten outlines; the ridge of snow around them |
| 12 | Height | 29 | snowfield drift + new snow + berm − depth + crumbs |

![Timeline in seconds: seven boot prints pressed between 0.1 and 3.7 s, the first three below the frame; the body falls from 4.15 to 4.8 s; legs and arms press in around 4.2–4.5 s; three sweep strokes from 4.9 to 9.25 s; a still band to 10.3 s; the new snow fills from 10.3 to 14.4 s; a still band to 15 s; flakes fall the whole time](images/timeline.png)

The grey bands are the two moments of stillness: between the last stroke and the fill (9.25–10.3 s), and after
the fill (14.4–15 s). Only the flakes move there.

The object's own tree, `PA_Snow_GN`, is small: it makes the clock for the fill, calls `PA_Snow Height` on a grid,
and calls it again for the flakes.

![The tree PA_Snow_GN: three frames, snowfall clock, snowfield and falling snow, joined into the output](images/nodes-main.png)

| Section of `PA_Snow_GN` | Nodes | Job |
|---|---|---|
| Snowfall clock | 4 | Fill 0 → 1 between 10.3 and 14.4 s, unless `Fill override` is set |
| Snowfield | 10 | a 9 × 9 m grid raised to h; `press` stored for the material |
| Falling snow | 34 | 9000 flakes falling onto the same h |

---

## The object: `PA_Snow_GN`

### Snowfall clock

![PA_Snow_GN section 1: Scene Time into a smoothstep Map Range from 10.3 to 14.4, labelled fill 0→1; a Less Than node compares the Fill override input with 0 and a Switch picks the override or the clock; the result is labelled fill](images/nodes-main-1-snowfall-clock.png)

`fill 0→1 (smoothstep)` is a Map Range in Smooth Step mode: 0 until 10.3 s, 1 from 14.4 s. The modifier input
`Fill override` defaults to −1. A Less Than node checks it against 0, and the Switch labelled `fill` uses the
clock while the override is below 0, and the override itself otherwise.

> **Try it:** set `Fill override` on the modifier to 0.5 and scrub. Every frame now shows the angel half filled,
> while the walk, the fall and the strokes still play. At 1 the prints are almost gone before they finish.

### Snowfield

![PA_Snow_GN section 2: a Grid labelled field 9 × 9 m with 1400 × 1400 vertices, moved 1.8 m in y; its Position split into X and Y feeds the snow height group with Scene Time and fill; Set Position raises it by Height, Store Named Attribute press, Set Shade Smooth and Set Material PA_Snow](images/nodes-main-2-snowfield.png)

`field 9 × 9 m` is a Grid of 1400 × 1400 vertices, about one vertex every 6.4 mm, moved 1.8 m up the y axis so
that it covers the camera's view. Each vertex reads its own x and y, `snow height` returns h and the press, and
`raise to h` moves the vertex up by h. The press is stored as the attribute `press`, which the material uses
(Appendix A). That is the whole snowfield: one Set Position.

### Falling snow

![PA_Snow_GN section 3: Points labelled flakes, count 9000; Random Value nodes for start x, start y, phase, speed and wobble; the position is x0 + 0.16 t plus a sine wobble; a Fraction node gives the height above the snow; a second snow height group, labelled snow under the flake, adds the ground height; the radius shrinks with a smoothstep labelled settle](images/nodes-main-3-falling-snow.png)

The 9000 `flakes` are Points with random start positions (x from −4.2 to 3.2 m, y from −2.6 to 5.5 m) and random
speeds of 0.75 to 1.15 m/s. Each flake drifts 0.16 m/s along x with a small sine wobble. Its height is
`height above the snow` = fract(u − t·v / 4.6) × 4.6: it falls 4.6 m, then wraps back to the top, which is above
the camera.

The flake does not fall to z = 0. `snow under the flake` calls `PA_Snow Height` again at the flake's own x and y,
so every flake lands on the snow as it is at that moment: on the berm, or deep in a wing. The radius is a random
0–6 mm (squared, so most flakes are small) plus 3 mm that the smoothstep `settle (shrink on touch)` takes away in
the last 3 cm of the fall, so the flake sinks into the snow instead of sitting on top.

---

## 1 · Crumbly, lumpy snow

![Section 1: three Noise Textures per axis at scales 1.8, 10 and 45 added to X and Y, labelled x warped and y warped; Fill × 0.22 labelled blur σ; a noise at scale 7 labelled uneven press](images/nodes-snow-1-crumbly-lumpy-snow.png)

Real snow angels are not drawn with a compass. Before any shape is measured, the point itself is moved: `x warped`
and `y warped` add three octaves of noise to X and Y.

| Scale | Shift | What it does |
|---|---|---|
| 1.8 | ± 4.5 cm | the whole outline wanders, like a body that is not quite straight |
| 10 | ± 1.2 cm | the edges are lumpy |
| 45 | ± 4 mm | the edges crumble |

Every shape below is measured at the warped point, so they all wander together and stay joined. Two more values are
made here:

- `blur σ` = Fill × 0.22. This is the width of the blur that stands in for the new snow: 0 before the snowfall,
  22 cm when it is complete.
- `uneven press` = 1 + (noise − 0.5) × 0.5, between 0.75 and 1.25 at noise scale 7. Every dent is multiplied by
  it in section 10, so the snow gives way more in some places than others.

> **Try it:** set both Multiplies after the scale 1.8 noises (0.09, one for x and one for y) to 0. The outline
> stops wandering and the angel becomes noticeably more regular, like a drawing of a snow angel.

---

## 2 · Body outline: five soft ellipses

![Section 2: five Ellipse SDF groups labelled hips, waist, shoulders, neck and head, chained through four Smooth Min groups labelled + waist, + shoulders, + neck and the last one body outline (smooth union)](images/nodes-snow-2-body-outline-five-soft-ellipses.png)

The body is five ellipses on the centre line (x = 0), from the hips up to the head:

| Part | Centre y | Radii x × y |
|---|---|---|
| `hips` | −0.02 | 0.19 × 0.16 |
| `waist` | 0.17 | 0.165 × 0.14 |
| `shoulders` | 0.36 | 0.225 × 0.15 |
| `neck` | 0.54 | 0.08 × 0.10 |
| `head` | 0.69 | 0.105 × 0.125 |

Each `PA_Ellipse SDF` returns an approximate signed distance: negative inside, positive outside, about the distance
in metres near the edge. The ellipses are joined by `PA_Smooth Min` with K = 0.09. A plain minimum would leave a
sharp notch where the waist meets the hips; the smooth minimum fills the corner with a 9 cm fillet, so the outline
reads as one soft body.

### Inside `PA_Ellipse SDF`

![The group PA_Ellipse SDF: (X − Cx) / Rx and (Y − Cy) / Ry, the length of that vector minus 1, times the smaller radius](images/nodes-ellipse.png)

Scale the point so the ellipse becomes a unit circle: u = (X − Cx) / Rx, v = (Y − Cy) / Ry. Then √(u² + v²) − 1 is
the distance to that circle, and multiplying by the smaller radius brings it back to metres. It is not an exact
ellipse distance: it is exact along the short axis and a little short along the long one, which is all a soft
body needs.

### Inside `PA_Smooth Min`

![The group PA_Smooth Min: inputs A, B and K; the negated maximum of −A and −B plus h² × K × 0.25, where h = max(K − |A − B|, 0) / K](images/nodes-smin.png)

smin(A, B, K) = min(A, B) − h²·K / 4, with h = max(K − |A − B|, 0) / K. Far from the seam (|A − B| ≥ K) it is the
plain minimum. Where the two are close, it digs a little deeper, at most K / 4, which rounds the corner. The group
builds it as −smax(−A, −B, K), the same formula turned over.

---

## 3 · The fall: hips first

![Section 3: y warped + 0.1 times 1.176, clamped, times 0.4 plus 4.15, labelled touch-down time: hips → head; a smoothstep labelled body pressed; three Gaussians in y added to 0.135, labelled deeper at hips, shoulder blades, head; the body SDF plus (1 − pressed) × 1 m; a Dent group labelled body dent; two more smoothsteps labelled hips down (legs on) and back down (arms on)](images/nodes-snow-3-the-fall-hips-first.png)

A person falling back into snow lands on the hips first, then the back, then the head.
`touch-down time: hips → head` gives each point its own time: 4.15 s at y = −0.1 (the hips), rising linearly to 4.55 s at y = 0.75 (the top
of the head). `body pressed` then runs from 0 to 1 over the next 0.22 s. So the dent spreads up the body in 0.4 s.

The body SDF is `body outline (smooth union)` + (1 − pressed) × 1 m, labelled `body SDF (+1 m until pressed)`. Before a point is
pressed its SDF is pushed a metre outside, so it is far from every edge: no dent and no berm. As the press runs to
1, the offset goes to 0 and the real outline appears.

`deeper at hips, shoulder blades, head` sets the depth: 13.5 cm, plus three Gaussian bumps along y, 5.5 cm at the
hips (y = −0.02), 3 cm under the shoulder blades (y = 0.36) and 1.5 cm at the head (y = 0.70). The heaviest parts
sink deepest. The depth is multiplied by the press, and `body dent` turns all of this into a dent (below).

Two more clocks leave this section: `hips down (legs on)` starts at 4.15 s and `back down (arms on)` at 4.30 s.
The legs and arms only exist once the body that owns them is down.

### Inside `PA_Dent`

![The group PA_Dent: Edge and Inner each combined with Sigma as square roots of sums of squares; Width / √(Width² + Sigma²) labelled depth kept W/√(W²+σ²); a smoothstep Map Range labelled wall profile from the outer edge to minus the inner edge; Depth × kept × profile](images/nodes-dent.png)

Every dent in the piece, body, arms, legs and boot prints, goes through this group. It takes an SDF and four
sizes:

| Input | Meaning |
|---|---|
| `Depth` | how deep the dent is at its floor |
| `Width` | how wide the dent is, for the fill |
| `Edge` | how far outside the outline the wall starts |
| `Inner` | how far inside the outline the floor starts |
| `Sigma` | the blur of the new snow (`blur σ`) |

The `wall profile` is a smoothstep that runs from SD = Edge (0) to SD = −Inner (1): a short rounded lip outside the
outline and a longer slope inside. The body uses Edge 1.4 cm and Inner 8.5 cm, so its wall is soft; a boot print
uses 0.6 cm and 1.5 cm, so it is crisp.

Then the snowfall. A Gaussian blur of width σ does two things to a step: it widens the edge, and it lowers the
floor of anything narrow. The group does both in closed form:

- the edge and inner widths become √(Edge² + σ²) and √(Inner² + σ²);
- the depth is multiplied by `depth kept W/√(W²+σ²)`.

![Two plots. Left: the share of the depth left against Fill for a boot print, an arm, the body and a wing floor; the boot print drops fastest to about 0.16, the wing floor slowest to about 0.35; the tread and sweep lines drop to zero almost at once. Right: a cross-section of one boot print at Fill 0, 0.25, 0.5 and 1: a sharp 8.5 cm deep box becomes a wide shallow V on top of 4 cm of new snow](images/fill-curves.png)

So with the same σ, the 10 cm wide boot print keeps less of its depth than the 50 cm wide wing floor: the prints
fill first, the wings last, just as in real snow. (The curves on the left also include the extra 0.62 × Fill
sink from section 10.)

> **Try it:** in `body dent`, set Inner from 0.085 to 0.02. The body dent gets steep walls, like a mould instead
> of a soft hollow.

---

## 4 · Sweep clock and arms

![Section 4: the Sweep Clock group fed by Time; its Now and Reached outputs mapped to arm angles labelled arm angle now and widest arm angle so far; four Limb Sweep groups labelled right arm, swept; right arm, now; left arm, swept; left arm, now; each SDF plus (1 − back down) × 1 m, labelled right wing SDF, right arm SDF and so on; four Dent groups labelled wing floor and arm pressing](images/nodes-snow-4-sweep-clock-and-arms.png)

`sweep clock` returns two numbers between 0 (rest) and 1 (a full stroke):

- **Now**: where the limbs are at this moment;
- **Reached**: the widest they have been so far.

![The sweep clock over time: Now rises and falls three times between 4.9 and 9.25 s, peaking at 0.74, 0.87 and 1.0; Reached follows Now up and then holds each peak until the next stroke passes it](images/sweep-clock.png)

The right arm turns from −78° (alongside the body) to 97° (over the head), angles measured from +x. So
`arm angle now` = −78° + Now × 175° and `widest arm angle so far` = −78° + Reached × 175° (in radians in the
nodes: −1.361 and 3.054).

Each arm is measured twice through `PA_Limb Sweep`, with the shoulder at (±0.19, 0.43) and a length of 0.69 m:

| Call | Lo → Hi | Radius root → tip | Becomes |
|---|---|---|---|
| `right arm, swept` | rest → widest so far | 6 → 4.5 cm | `right wing SDF`, the whole pie slice |
| `right arm, now` | now → now (one pose) | 7 → 5.5 cm | `right arm SDF`, the arm lying there |

The left arm is the same with Mirror = −1. Both get the 1 m offset until `back down (arms on)`. Then two dents per
arm:

- `wing floor`: the swept area, 6.2 cm deep, Width 0.5. The snow the arm pushed aside.
- `arm pressing`: the arm itself, 10.5 cm deep, Width 0.13. The arm is heavier than the snow it sweeps, so it
  presses a deeper groove wherever it is now, and that groove moves with each stroke.

### Inside `PA_Sweep Clock`

![The group PA_Sweep Clock, three frames. a · Strokes done: (Time − 4.9) × 0.690, clamped to 0..3. b · Where the limb is now: an amplitude that grows from 0.68 to 1, times (1 − cos 2πu) / 2. c · Widest reach so far: the amplitude of the last peak passed, switched on by a sharp smoothstep, and the maximum with Now](images/nodes-clock.png)

| Frame | Formula | Why |
|---|---|---|
| `a · Strokes done` | u = clamp((t − 4.9) / 1.45, 0, 3) | three strokes of 1.45 s, from 4.9 s |
| `b · Where the limb is now` | Now = amp(u) × (1 − cos 2πu) / 2 | out and back in each stroke; the cosine eases both ends |
| `c · Widest reach so far` | Reached = max(Now, amp(n + 0.5) × step(u − n − 0.5)) | holds the last peak |

amp(u) = clamp(u / 2.5) × 0.32 + 0.68, so the peaks (at u = 0.5, 1.5, 2.5) reach 0.744, 0.872 and 1.0: each stroke
goes further, like a child who gets the hang of it. In frame c, n = max(floor(u − 0.5), 0) is the last peak passed, and
the smoothstep from 0.48 to 0.5 switches its value on just before the peak. Taking the maximum with Now means
Reached follows Now up to each new peak and never falls back. This is the only "memory" in the piece, and it is a
formula of t.

> **Try it:** in `a · Strokes done`, change the 3 in the Minimum node labelled `strokes done` to 1. The arms make one small stroke (to 0.744),
> then lie still. The wings stay small, because Reached never gets further.

### Inside `PA_Limb Sweep`

![The group PA_Limb Sweep, three frames: a · Angle and distance about the joint, b · How far outside the swept range, c · Distance to the nearest pose](images/nodes-limb.png)

This is the one idea in nodes. The inputs are the point (X, Y), the joint (`Pivot X`, `Pivot Y`), `Mirror` (1 for
the right, −1 for the left), `Mid` (which way the limb's frame faces), the swept range `Lo` → `Hi`, the length, the
radius at root and tip, a `Bend` and a `Seed`.

**a · Angle and distance about the joint**

![Frame a: X − Pivot X times Mirror, Y − Pivot Y, rotated by −Mid with Cosine and Sine; Arctan2 gives φ about the joint, the length gives ρ from the joint](images/nodes-limb-1-angle-and-distance-about-the-joint.png)

Move the joint to the origin, mirror x for the left side, and turn by Mid so that angle 0 points along the limb's
reference direction (0 for arms, −90°, straight down the body, for legs). Then `φ about the joint` is the point's
angle and `ρ from the joint` its distance.

**b · How far outside the swept range**

![Frame b: Bend × smoothstep(ρ, 0.22, 0.6) labelled elbow / knee bend; a 1D noise of ρ minus 0.5, times 0.16, labelled strokes never quite repeat; Lo and Hi shifted by both; the maximum of Lo − φ and φ − Hi and 0, labelled angle outside the sweep](images/nodes-limb-2-how-far-outside-the-swept-range.png)

`angle outside the sweep` = max(Lo − φ, φ − Hi, 0). It is 0 for any point whose angle lies inside the swept range,
and otherwise tells how far the point is past the nearer end. That one Maximum is the clamp from the one idea.

Two things make the slice less geometric:

- `elbow / knee bend`: beyond 22 cm from the joint the range turns by up to `Bend` radians (−0.12 for arms, 0.04
  for legs), reached at 60 cm. The forearm angles a little away from the upper arm.
- `strokes never quite repeat`: (noise of ρ − 0.5) × 0.16, so ± 0.08 rad (about ± 4.6°). It widens the range at
  some distances from the joint and narrows it at others, so the straight sides of each fan (the limb at rest and
  at its widest) waver along their length, and so does the limb lying there now (Lo = Hi).

**c · Distance to the nearest pose**

![Frame c: ρ × sin(min(angle outside, 1.5)) labelled sideways to the nearest pose; Length plus a 1D noise of φ labelled reach (wobbles stroke to stroke); ρ − reach clamped at 0 labelled past the hand / boot; a radius from R Root to R Tip; the square root of both squares minus the radius, labelled limb SDF](images/nodes-limb-3-distance-to-the-nearest-pose.png)

The nearest pose is the limb at the clamped angle, a ray from the joint. The distance from the point to it has two
parts:

- `sideways to the nearest pose` = ρ × sin(angle outside): the perpendicular distance to that ray. Inside the range
  it is 0. (The angle is capped at 1.5 rad so points behind the joint stay sensible.)
- `past the hand / boot` = max(ρ − reach, 0): how far the point is beyond the end of the limb. The reach is the
  length ± 7.5 cm of noise along φ, so each stroke ends at a slightly different distance and the outer arc of the
  wing is slightly ragged.

`limb SDF` = √(sideways² + past²) − radius, where the radius runs from `R Root` at the joint to `R Tip` at the reach
(`radius: root → tip`). This is a tapered capsule swept round the joint: with Lo = Hi it is a single tapered limb,
and with Lo < Hi it is the whole fan the limb has covered.

> **Try it:** in frame b, set the 0.16 in `strokes never quite repeat` to 0. The straight sides of the wings and
> leg fans become clean straight lines from the joint, and the limbs lie dead straight apart from their bend. The
> outer arcs still wobble: that comes from `reach (wobbles stroke to stroke)` in frame c.

---

## 5 · Sweep lines

![Section 5: for each arm, a smoothstep of the wing SDF from −0.015 to −0.06 (inner), the sine of ρ × 125.66 + noise × 14, a smoothstep of ρ / 0.69 from 0.35 to 0.92, a patchy noise mask, multiplied together and by 0.005; both arms added; the result times exp(−2π²σ²/0.05²), labelled sweep lines × exp(−2π²σ²/λ²)](images/nodes-snow-5-sweep-lines.png)

A real wing floor is not smooth: the fingers and sleeve scrape fine arcs around the shoulder. For each arm:

| Factor | Formula | Meaning |
|---|---|---|
| wave | sin(ρ × 2π / 0.05 + noise × 14) | ripples 5 cm apart, arcs centred on the shoulder (constant ρ) |
| inner | smoothstep of the wing SDF, −1.5 → −6 cm | only inside the wing, not on its wall |
| outer | smoothstep of ρ / 0.69, 0.35 → 0.92 | strong near the hand, faint near the shoulder |
| patchy | smoothstep of a noise, 0.47 → 0.68 | only in patches, as fingers lift and land |

Amplitude 5 mm. The noise × 14 in the phase wobbles each ripple, so they are not perfect circles.

Then the snowfall. A Gaussian blur of width σ scales a sine of wavelength λ by exp(−2π²σ²/λ²). With λ = 5 cm, the
lines are down to about 1 % by σ = 2.4 cm, when Fill is about 0.11: with the tread, they are the first thing the new snow
erases (the dashed curve in the fill plot above).

---

## 6 · Legs

![Section 6: Now and Reached mapped to leg angles labelled leg angle now and widest leg angle so far; four Limb Sweep groups for the right and left leg, swept and now; each SDF plus (1 − hips down) × 1 m; four Dent groups labelled leg fan floor and leg pressing](images/nodes-snow-6-legs.png)

The legs are the arms again with other numbers, driven by the same clock, so arms and legs sweep together:

| | Arms | Legs |
|---|---|---|
| joint | shoulders (±0.19, 0.43) | hips (±0.095, −0.03) |
| reference direction (`Mid`) | +x, 0 | down the body, −90° |
| rest → widest | −78° → 97° | −1° → 30° (outwards) |
| length | 0.69 m | 0.90 m |
| swept radius root → tip | 6 → 4.5 cm | 8.5 → 6 cm |
| live radius root → tip | 7 → 5.5 cm | 9 → 6.5 cm |
| `Bend` | −0.12 | 0.04 |
| floor dent | `wing floor` 6.2 cm, W 0.5 | `leg fan floor` 7.5 cm, W 0.45 |
| pressing dent | `arm pressing` 10.5 cm, W 0.13 | `leg pressing` 12 cm, W 0.16 |
| on from | `back down (arms on)` 4.30 s | `hips down (legs on)` 4.15 s |

---

## 7 · Boot prints: one point per step

![Section 7: a Mesh Line labelled print centres with 14 points; Index Switches labelled centre, heading, step time and depth set the position and store three attributes; Delete Geometry labelled steps not taken yet removes points whose tstep is greater than Time; Sample Nearest labelled nearest print at the warped point; Sample Index reads centre, heading, tstep and pdepth of that print; outputs along the nearest sole, this print pressed and print depth now](images/nodes-snow-7-boot-prints-one-point-per-step.png)

The walker leaves 14 prints. A Mesh Line of 14 points gets its positions and three attributes from Index Switches:

| Attribute | What it holds |
|---|---|
| position (`centre`) | where the print is |
| `heading` | which way the boot points |
| `tstep` (`step time`) | when the boot comes down, in seconds |
| `pdepth` (`depth`) | how deep this print is, 7.5 to 9.5 cm |

The numbers come from a small walk: twelve steps 0.37 m apart, alternating 10 cm left and right of a gently curved
path, then two prints side by side, toes towards the camera, where the walker stops and turns (at 3.2 and 3.52 s).
Steps are 0.62 s apart. Seven of the walking steps happen before the clip starts. The other seven are pressed
during the clip (see the timeline), but the first three land below the bottom edge of the frame: you see the walker
arrive with the print at 2.0 s, one more at 2.55 s, and the two side by side.

`steps not taken yet` deletes every point whose `tstep` is later than Time, so a print does not exist before its
step. `nearest print` (Sample Nearest) finds which remaining print is closest to the warped point, and Sample Index
reads that print's centre, heading, step time and depth. From those:

- `along the nearest sole` = the distance from the print centre along its heading, used for the tread;
- `this print pressed` = a smoothstep over 0.22 s from its step time;
- `print depth now` = depth × pressed.

---

## 8 · Soles in 3D: hovering until pressed

![Section 8: a Quadrilateral curve in Trapezoid mode labelled sole outline, 0.088 by 0.112 by 0.29 m, with a Fillet Curve labelled round the corners; (1 − pressed) × 0.3 labelled lift; Set Position labelled unpressed soles hover; Instance on Points labelled a sole on every print, Realize Instances and Curve to Mesh labelled sole rims (edges); Fill Curve labelled one sole area (face), instanced and realized as sole areas (faces); two Geometry Proximity nodes, distance to a rim and distance to a sole; a compare labelled inside a sole? and a Switch labelled sole SDF (hovering: for the berm)](images/nodes-snow-8-soles-in-3d-hovering-until-pressed.png)

A sole is a trapezoid, 8.8 cm wide at the heel and 11.2 cm at the toe, 29 cm long, with its corners rounded by a
4 cm `round the corners` fillet. It is placed on every print, turned by `sole turn (heading − 90°)`.

To get a signed distance to a set of curves, the section uses two Geometry Proximity nodes, both sampled at
`this point on the snow (x, y, 0)`:

- `distance to a rim`: to the outline edges (Curve to Mesh of the soles);
- `distance to a sole`: to the filled sole faces.

Outside a sole both are the same distance. Inside a sole that lies on the snow, the face is 0 away and the rim is
not. `inside a sole?` tests whether the face is nearer than the rim; the SDF is then −(distance to the rim),
otherwise +(distance to the rim).

### Trick · a sole that has not landed yet hovers above the snow

Each print has to switch on at its own step time, like the body parts in section 3. A print does not exist before
its step (section 7 deletes it), and then it should press in over 0.22 s. The obvious way would be to add
(1 − pressed) × 1 m to the SDF, using the pressed value of the nearest print. That breaks: the nearest print
changes abruptly on the border halfway between two prints, so the offset jumps there, and the berm of the older
print is cut along that line while the new one goes down.

Instead, every sole that is not pressed yet floats: `lift = (1 − pressed) × 0.3 m`, applied by
`unpressed soles hover` before the soles are built. The Proximity distances are 3D, so a sole that has just appeared is simply far
away, 30 cm up. As the boot comes down, the sole descends onto the snow over 0.22 s and its distance shrinks
smoothly. Proximity always measures all soles at once, so there is no border and nothing jumps.

The inside branch then reads 2 × (distance to a sole) − (distance to a rim). For a sole on the snow that is −(rim
distance), as above. For a sole hovering at height z above a point e inside its outline, it is
2z − √(z² + e²), which is positive (outside) while the sole is high and falls smoothly to −e as z reaches 0. On
the outline itself, e = 0 and both branches give z, so the switch never makes a step.

One detail: Fill Curve flattens its result to z = 0. So the section fills **one** sole first (`one sole area
(face)`) and then instances that face onto the hovering points, rather than filling the hovering curves.

The result, `sole SDF (hovering: for the berm)`, is only used for the berm in section 11.

---

## 9 · Print dent and tread

![Section 9: the same sole curve and face instanced on the print points without the hover, labelled sole rims on the snow and sole areas on the snow; two Proximity nodes labelled distance to a rim (flat) and distance to a sole (flat); a switch labelled sole outline SDF; a Dent group labelled print dent; a sine of along × 330.7, times 0.004, times a smoothstep of the outline from −0.012 to −0.022, times pressed, times exp(−2π²σ²/0.019²), labelled tread](images/nodes-snow-9-print-dent-and-tread.png)

Why not use the hovering SDF for the dent too? Because a sole coming down from above is "inside" first along its
centre line, where it is furthest from the rim: the dent would open as a thin slit and then widen. A boot comes
down flat. So the dent uses the same soles placed **on** the snow (`sole rims on the snow`,
`sole areas on the snow`) and their plain `sole outline SDF`. The whole outline is there from the step time, and only the depth grows,
through `print depth now`.

`print dent` uses Width 0.10, Edge 0.6 cm and Inner 1.5 cm: steep walls, and among the first dents to fill.

The tread (`tread × exp(−2π²σ²/λ²)`) is a ripple across the sole: sin(along × 2π / 0.019) × 4 mm, ridges 1.9 cm apart, faded in
from 1.2 to 2.2 cm inside the outline so the rim stays clean, and multiplied by the press. Like the sweep
lines, it fades with exp(−2π²σ²/λ²), here with λ = 1.9 cm: it is gone almost as soon as the snowfall starts.

> **Try it:** in `print dent`, set Inner from 0.015 to 0.05. The prints become shallow bowls rather than crisp
> boot shapes.

---

## 10 · Deepest dent, then the fill

![Section 10: the body dent, four arm dents, four leg dents and the print dent, each raised to the 6th power and added through Add d⁶ groups; the sum to the power 1/6 labelled deepest dent (6-norm: no crease, 0 where all are 0); times uneven press, plus the sweep lines times a smoothstep of the depth, plus the tread; times (1 − Fill × 0.62), labelled depth after fill](images/nodes-snow-10-deepest-dent-then-the-fill.png)

There are ten dents: the body, two `wing floor`, two `arm pressing`, two `leg fan floor`, two `leg pressing` and
the `print dent`. They overlap (an arm lies on its wing floor, the legs start under the hips), and the snow must be
as deep as the deepest of them, without a crease where two meet.

`deepest dent (6-norm: no crease, 0 where all are 0)` = (d₁⁶ + d₂⁶ + … + d₁₀⁶)^(1/6), built from nine `+ d⁶` groups (`PA_Add d⁶`: Sum + D⁶). This 6-norm
is close to the maximum: where one dent dominates it is the maximum, and where two equal dents meet it is 2^(1/6),
about 12 % deeper, which reads as the extra press where an arm lies on the wing. It is smooth everywhere, and it is
exactly 0 where all the dents are 0, which matters: a chain of smooth maxima adds up to K / 4 at each step even
where nothing is pressed, and that small offset turns rough under `uneven press`.

`depth after fill` = (deepest × `uneven press` + sweep lines × smoothstep(deepest, 2 → 5 cm) + tread) ×
(1 − 0.62 × Fill). The sweep lines only show where the floor is at least a few centimetres deep. The last factor
is the new snow settling into every dent: at full fill each dent has lost another 62 % of what the blur left.

---

## 11 · Union SDF and the pushed-up berm

![Section 11: nine Smooth Min groups labelled ∪ chain the body SDF, four arm and wing SDFs, four leg SDFs and the sole SDF, with K = σ × 0.6 + 0.03 labelled fillet grows with σ; berm edge and berm reach as square roots of σ² plus a constant; a noise labelled berm height; a smoothstep of the union across the edge times exp(−max(union, 0) / reach), labelled pushed-up berm](images/nodes-snow-11-union-sdf-and-the-pushed-up-berm.png)

Snow pressed down has to go somewhere: it piles up in a low ridge around the edge. To find "around the edge" the
section merges all ten outlines into one `union SDF`, with `PA_Smooth Min` again. Its K, `fillet grows with σ` =
0.6σ + 0.03, starts at 3 cm and grows as the snow falls, so the ridges between the wings and the body merge.

The berm is a ramp across the edge times a decay outwards:

berm = height × smoothstep(union, −e, e + 0.02) × exp(−max(union, 0) / L)

| Value | Formula | At Fill 0 → 1 |
|---|---|---|
| `berm edge √(σ² + 0.012²)` | e | 1.2 cm → 22 cm |
| `berm reach √(σ² + 0.075²)` | L | 7.5 cm → 23 cm |
| `berm height (lumpy, flattens with σ)` | 0.034 × (0.35 + 1.3 × noise) × 0.075 / L | about 3.4 cm → 1.1 cm |

The noise (scale 3.5) makes the berm higher in some places than others, like real snow pushed by a sleeve. As σ
grows, the ridge gets wider and lower in proportion (× 0.075 / L), roughly keeping its volume, which is what a blur
does to a bump.

> **Try it:** set the 0.034 in the Multiply that feeds `berm height (lumpy, flattens with σ)` to 0. The dents are still there, but the raised rim around them is
> gone, and with it the bright moonlit ridges that outline the wings.

---

## 12 · Height

![Section 12: two noises of the raw X and Y labelled drifted snowfield; a noise at scale 26 labelled loose snow, crumblier where pressed; Fill × 0.04; base + new snow + berm − depth + crumbs labelled height; deepest dent / 0.17, clamped, times (1 − Fill), labelled press (for the material)](images/nodes-snow-12-height.png)

h = `drifted snowfield` + Fill × 0.04 + `pushed-up berm` − `depth after fill` + `loose snow, crumblier where pressed`

- `drifted snowfield`: two noises of the raw X and Y (not warped): ± 3.5 cm at scale 0.35, long soft drifts, and
  ± 2 mm at scale 6.
- Fill × 0.04: 4 cm of new snow on the flat by the end.
- `loose snow, crumblier where pressed`: a fine noise at scale 26, ± 2.5 mm on the flat, up to ± 8.5 mm where the
  dent is 4 cm or deeper (pressed snow breaks into crumbs). The new snow smooths it to 30 % (× (1 − 0.7 Fill)).

`press (for the material)` = deepest dent / 0.17, clamped to 1, times (1 − Fill): 1 in the deepest part of the body
dent, 0 on the untouched snow and under new snow. The material uses it to make pressed snow a little glossier.

---

## Appendix A · Materials, moon and camera

### `PA_Snow`

![The material PA_Snow: a Voronoi texture at scale 260 and a Noise at scale 70 as two chained Bump nodes; a second Voronoi at scale 300 whose cell colour picks glint cells and tilts their coat normal; a Principled BSDF with subsurface](images/nodes-mat-snow.png)

| Part | Setting | Why |
|---|---|---|
| Principled BSDF | Base (0.93, 0.95, 0.98), IOR 1.31 (ice) | white snow, slightly cold |
| Roughness | 0.6 − 0.22 × `press` | packed snow is a little smoother |
| Subsurface | weight 1, radius (0.55, 0.8, 1.0) × 6 mm, Random Walk | light enters the grains; blue travels furthest |
| `grains 4 mm` | Voronoi scale 260 → Bump 0.35, 2 mm | single grains |
| `loose clumps` | Noise scale 70, detail 6 → Bump 0.3, 4 mm | clumps of grains |
| `glint cells` | Voronoi scale 300; cells with red > 0.97 get Coat 1, roughness 0.1 | about 3 % of grains are ice facets |
| Coat Normal | normalize(normal + (cell colour − 0.5) × 0.9) | each facet tilted its own way, so each catches the moon at a different angle |

### `PA_Flake`

![The material PA_Flake: Principled with subsurface mixed 0.55 with Translucent, plus a faint Emission; a Light Path node's Is Shadow Ray switches to Transparent](images/nodes-mat-flake.png)

A flake is a loose lattice of ice: it scatters light from every side. A plain white sphere would show its shadowed
side to the camera and read as a dark speck, so the flake mixes a Principled (subsurface 0.6) 45 / 55 with a
Translucent BSDF and adds a faint blue Emission (0.32). And under a moon only 14° high, a solid flake would throw a shadow four
times its length on the snow, a dark dash that reads as dirt. `Is Shadow Ray` switches the flake to Transparent for
shadow rays, so flakes cast no shadow.

### Moon, sky and camera

| | Setting |
|---|---|
| moon (`PA_Moon`) | Sun light, strength 3.6, colour (0.70, 0.80, 1.0), angle 0.5°, 14° above the horizon, from the left and behind the head (azimuth 140° from +x) |
| sky (`PA_Night`) | Background (0.02, 0.03, 0.06), strength 0.34 |
| camera (`PA_Cam`) | 35 mm, 4.1 m from (0, −0.15, 0), 56° below the horizon, at the feet end, turned 8°; depth of field at f/4, focused at 4.1 m |

The moon is low so that it rakes across the snow: every dent has a lit wall and a shadowed wall, every berm a bright
side, and the sweep lines and tread only show because of it. Coming from slightly behind the head, it also gives the
snow a faint sheen against it.

---

## How it was rendered

Cycles, 128 samples (adaptive, threshold 0.01) with the OpenImageDenoise denoiser, motion blur (shutter 0.5) for the
flakes, AgX with the Medium High Contrast look at exposure −0.6, and a light bloom. Glossy and caustic paths are
limited (indirect clamp 10, caustics off). Each frame evaluates the height formula on 1.96 million grid vertices
plus the 9000 flakes before it renders. The 360 frames were split between a Mac (Metal) and a second PC with an RTX
4060 (OptiX, about 37 s a frame there); a frame rendered on both machines matched at 53.8 dB PSNR, so the two sets
of frames could be interleaved.

The frames were then graded with one ffmpeg filter chain, the same for every frame: a tone curve that spreads the
snow's narrow band of greys (the dents keep their detail), a small push of the shadows towards blue, a soft glow on
the brightest rims, and a vignette that leaves the middle untouched and darkens the corners by up to 34 %. The
first 30 frames (empty snow) were cut. The storyboard above shows the graded frames.

---

## Try it yourself

1. **More snow.** In section 1, change the 0.22 in `blur σ` to 0.4. At the end of the clip the boot prints are
   nearly gone (about 9 % of their depth instead of 16 %), the body keeps 27 % instead of 33 %, and its walls
   spread over about 40 cm instead of 22 cm.
2. **One big stroke.** In `PA_Sweep Clock`, frame a, change the 3 in `strokes done` to 1, and in frames b and c change
   the Multiply 0.4 (1 / 2.5) to 2 (1 / 0.5). Now the first stroke goes all the way to 1: one full sweep, then
   stillness.
3. **Wider legs.** The leg angles are −1° + Now × 31°, in radians in section 6 (the Multiply 0.541 after
   `sweep clock › Now` and the one after `sweep clock › Reached`). Set both to 0.80: the legs open to about 45° and the fans get
   half as wide again.
4. **A heavier walker.** In section 7, the depth Index Switch holds 7.5–9.5 cm per print. Double them: the prints
   are deeper, and they also keep more of their shape at the end, since the fill keeps a share of the depth.
5. **Turn the moon round.** Rotate `PA_Moon` about Z by 90°, so it comes from the left and the feet end instead of
   behind the head. The relief stays just as strong, but the shadows swap sides: the walls nearest the camera
   go dark, the far walls and rims light up, and the wings seem to tilt the other way.
6. **Rebuild from scratch.** Start with a grid, a Set Position, and one `PA_Ellipse SDF` through `PA_Dent`. Add a
   `PA_Limb Sweep` with Lo = rest and Hi = rest + 1.0, and watch the slice appear. Then add the clock, and only then
   the berm and the fill.

*Made with Blender 5.3 Geometry Nodes for [Nodevember](https://nodevember.com) 2026, Day 27 · Ghost.*
