# build123d-modeling

**Hermes Agent skill: parametric CAD discipline with build123d** —
measured-first constants, docs-first modeling, headless verification
gates, and calibration against printed rounds.

A full worked example from a real project (Cassis, a printed tent-stove
lamp) lives at the bottom of this README: [Worked example](#worked-example).

The skill encodes the modeling session end to end:

- **Measured first** — every constant is a named parameter with a source
  comment; caliper beats datasheet; published measures before invention.
- **Docs first** — official build123d references/examples/challenges
  consulted before any builder code, with an applicability report.
- **Layered modules** — one importable side-effect-free module:
  hardware constants → master size + scale → ratio tolerances → derived
  values → pure `create_*()` builders → assembly → plate pipeline.
- **Headless verification** — uv-provisioned build123d + OCP wheels,
  bbox/volume/intersection/validity gates, honest hidden-line views
  (never shaded meshes as evidence).
- **Printed-round calibration** — hole shrink remeasured per round, fit
  classes with distinct gates, printed-hardware compatibility rules.
- **Stepped protocol** — full draft plan approved before step 1; one
  primitive per step, one render per step, explicit go between steps.

## Repository layout

| Path | Role |
|---|---|
| `SKILL.md` | The skill — session order, workflow rules, related projects |
| `references/verify-headless.md` | env recipe, honest rendering, gate set, API traps |
| `references/engraving.md` | text engraving: boolean discipline, sign rule, volume gates |
| `references/printed-lessons.md` | calibration + design lessons from printed rounds |

## Companion skill

- [kobra-s1-printing](https://github.com/shared-goals/kobra-s1-printing) —
  the print pipeline this skill feeds STLs into: slicing, verified bed
  layouts, mcp-raker upload/start, watchdogs.

## Related projects

- [cad-khana](https://github.com/cyberchitta/cad-khana) — agent-first
  assembly/test layer over build123d (claims, rendering).
- [VibeCAD](https://github.com/rawwerks/VibeCAD) — runnable example pack,
  bd_warehouse/gggears reference sheets.
- [build123d](https://github.com/gumyr/build123d) ·
  [docs](https://build123d.readthedocs.io) (reference, tutorials,
  examples, challenges).

## Install

Any agent that reads `SKILL.md` files can use this skill. For Hermes Agent,
clone it into your skills directory:

```bash
git clone https://github.com/shared-goals/build123d-modeling \
  ~/.hermes/skills/3d/build123d-modeling
```

## License

MIT — see [LICENSE](LICENSE).

---

## Worked example

A real pass of the strict flow, from the Cassis project (a decorative
tent-stove lamp printed on a Kobra S1). The prompts and answers below are
generalized from an actual agent session; every number is a real gate run.

### 1. The part, described by the author

> **Prompt.** *"disc diam 46.5 mm, height is random from 0.4 to 0.8 mm —
> it's a cover for the LED lamp which emulates flames"*

That is the whole specification. The agent does not invent dimensions:
46.5 mm becomes a measured hardware constant, 0.4–0.8 mm becomes a
height range, and the word "random" becomes a deterministic seed so a
reprint reproduces the same "flame" field.

The part takes the LED puck inside the lamp and dithers its coherent
light rings into a flicker — the cover sits between a red engraved plate
and the puck, over a Ø46.5 mm seat.

![The full part set across two beds - iso and right views](images/beds_iso_right.png)

### 2. Draft of possible approaches

Before any code, three approaches are written down with verdicts:

| Approach | Verdict |
|---|---|
| **A. Loft** — stack random-height sections from 0.4 to 0.8 mm and loft through them | rejected: a section stack this thin is fragile; lofting ragged outlines loves to twist |
| **B. Spheres sunk under the plane** — place spheres so their tops poke above the disc | rejected: whatever pokes out of overlapping spheres is hard to control; sub-plane geometry is left unmanaged inside the solid |
| **C. Sphere caps split by the base plane** — full spheres positioned so each cap tops out in 0.1–0.4 mm, then split by the base-top plane and union into the disc | **kept**: overhangs slope gently, no floating fins by construction, rich parameters (radius, height, density, seed) |

A modeler — human or agent — always pays the same debt: choose the
approach before drawing, not after.

### 3. Analysis and documentation

Docs precede code. Pages actually read for this part (direct URLs, not
from memory):

- [`extrude`](https://build123d.readthedocs.io/en/latest/reference/operations.html):
  circle sketch → `extrude(sk, 0.4)` — the base.
- [`Sphere`](https://build123d.readthedocs.io/en/latest/reference/objects.html):
  a centered sphere; r, arc_size1/2/3, align.
- [`split`](https://build123d.readthedocs.io/en/latest/reference/operations.html) +
  `Keep.TOP`: cut the sphere by the base-top plane, keep only the cap.
- Shallow-cap algebra: a 12 mm cap 0.1 mm tall rides a
  **R = (r² + h²)/(2h) ≈ 180 mm** carrier sphere — a centered Sphere
  would spill 180 mm below the part. This one formula decides between
  approaches B and C.
- A seeded `random.Random(SEED)` — determinism: same seed, same part.

Lesson from the first run (this is why the gates exist): the naive
centered-sphere version sailed all gates on Z and volume — the catches
were exact because the assert list demanded `bbox.min.Z` and the
ceiling `max.Z`, not "looks fine in render".

### 4. Step by step processing

The rule: one primitive per step, one render per step, explicit **go**
before the next. The geometry runs headless; views are honest
hidden-line projections, never shaded meshes.

**Step 1 — the flat disc.**

```python
COVER_D_F = 46.5     # measured
disc = extrude(Circle(COVER_D_F / 2), 0.4)
```

Gates: `1 solid; bbox 46.50 × 46.50 × 0.40; volume 679.3 mm³ == πr²h`.

![Step 1 render - flat disc, top, bottom and hidden-line iso](images/cover_step1_disc.png)

**Step 2 — the dome relief (seeded).**

```python
R = (r*r + h*h) / (2*h)
cap = Pos(x, y, 0.4 + h - R) * Sphere(R)
cap  = split(cap, bisect_by=Plane.XY.offset(0.4), keep=Keep.TOP)
```

Gates: `30/30 caps placed; 1 solid; Z 0.000..0.788 (ceiling ~0.8 and
bottom untouched); volume 868.1 mm³`.

![Step 2 render - domes fused into the base, clean rim](images/cover_step2_relief.png)

**Step 3 — a fused knob for the door** (from another round of the same
project; the same gates, another idiom):

```python
part += plane_door * Pos(...) * Cone(2.4, 4.8, 4.8, align=(Align.CENTER, Align.CENTER, Align.MIN))
```

Orientation probe: `contact 7871.9 mm² / down 1.3 mm²` — the mushroom
top faces up, the base sits on the bed.

![Mushroom knob on the door face - hidden-line iso](images/step2_knob_cone.png)

**Step 4 — text engraving** on the fire plate (same discipline, another
reference page):
`plate = extrude(sk, -WALL_T)` then `plate -= extrude(word_sk, -depth)`,
with a per-word volume assert (`120.89 mm³ removed vs 120.98 expected`,
ratio 0.999).

![The engraved fire plate before export](images/fire_plate_final.png)

### 5. Prepare for print

The modeling module ends where the print skill starts:

- the assembly builds and gates as one compound;
- every part gets an **orientation probe** — bed contact area vs
  down-facing area per candidate rotation — committed as numbers, not
  vibes;
- the print layout renders as a picture with the parts at their gated
  positions and the whole set passes bounds/overlap/solids asserts;
- STLs are generated, never stored ("published is regenerable").

![Bed plot and exploded iso of the single-bed layout](images/plate_A_no_tube_views.png)

From here the STL goes to the companion print pipeline —
[kobra-s1-printing](https://github.com/shared-goals/kobra-s1-printing),
whose worked example continues this same part to a physical watch print.

---

Everything above runs as agent-side modeling on the `main` branch of the
project repo (FreeCAD history of the first editions remains in the
[Cassis repo](https://github.com/bongiozzo/Cassis) README).
