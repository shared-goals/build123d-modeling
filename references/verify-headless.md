# Headless build123d verification recipe

## Environment (uv, user-space, no system Python touched)

The system Python often ships without pip, and OCP wheels for exotic
python/cpu combos may not be published — uv provisions its own CPython
and cadquery-ocp ships linux-aarch64 cp312 wheels. Everything below is
user-space, no apt, no system interpreter touched.

1. `uv python install 3.12` (uv itself: the official single-file
   installer into a user-space bin dir).
2. Ephemeral env: `uv venv <cache-dir>/cad-venv --python 3.12`, then
   `uv pip install --python <venv python> build123d`. The venv may be
   deleted after the run or left for the next iteration.
3. Run the headless script in the venv with the project's `build123d/`
   dir on `sys.path` (import WITHOUT the ocp_vscode viewer), build the
   part, `export_stl`, then print bounding box, volume, intersection
   volumes against every mating part, and `part.is_valid()`.
4. Keep the exported STL in the project tree.

## Honest views ready to send (the render-dispute killer)

- 3D shaded meshes (`Poly3DCollection` from `tessellate`) are
  painter's-algorithm: no depth sorting, thin overlapping walls bleed
  through and top/bottom can look identical. Treat them as eye candy only.
- For views that answer questions, use `part.project_to_viewport(
  viewport_origin=(x,y,z), viewport_up=(0,0,1), look_at=None)` — real
  hidden-line removal returning (visible, hidden) `EdgeSet`s. Plot visible
  edges solid (~1.6 lw) and hidden dashed (~0.6 lw, gray), equal aspect;
  one call per standard view: top `(0,0,+z)`, bottom `(0,0,-z)`, right
  `(+x,0,0)`, iso `(+x,-y,+z)`.
- When the question involves a FIT, project the POPULATED assembly (part +
  hardware), not the bare printed part — the answer can be readable
  only on the assembled state. A cross-section (`section(part, Plane...)`,
  plot face wires) settles "does the hole run through" better than any
  shaded view.
- Plot projected edges with LENGTH-AWARE sampling: glyph and fillet edges
  are BEZIERs — connecting their vertices with chords (or 12-point
  linspace) aliases curves into polygons and looks like broken letters
  (`В, С, О, Р`). `n = max(16, int(edge.length * 12))` keeps curves curves.
- Verify every image with vision before sending (standing rule); when the
  vision model is unavailable, gate the geometry instead (solids count,
  annular probes) and say so — an unverified picture is not a picture.

## build123d 0.13 API notes (observed traps)

- **Same-plane extrude rule.** In algebra mode
  `extrude(sketch_on_plane, amount)` pushes along the plane's normal (+Z
  by default). For an add/subtract feature pair (collar + bore), place
  BOTH sketches on the SAME source face and extrude BOTH the same
  direction: the outer `+=` dissolves into existing material (a no-op
  overlap is fine and wanted), the inner `-=` cuts the opening, and the
  leftover between the two circles becomes the collar/guide WITHOUT ever
  modeling it separately. Do not "physically hang" a feature below the
  face with a negative amount — that invents geometry the author never
  asked for.
- `a.intersect(b)` returns `None` when there is no intersection at all,
  and a `ShapeList` (no `.volume`) otherwise — sum volumes over its
  elements. `None` is the "exactly zero material shared" answer.
- Do not introspect a `Rotation`/`Location` for its axis — `.X`,
  `.rotation` etc. do not exist on 0.13 and probing attribute names
  burns turns. Carry the rotation's tag as a literal string next to the
  candidate in the candidate list; orientation reports print that tag.
- `Plane * Pos(...)` yields a `Location` on 0.13 — it has no
  `.offset()` (older envs returned a Plane that did). Repair by
  composition, not by calling offset: shift along the plane's normal
  with `plane = plane * Pos(0, 0, AMOUNT)`.
- `Box(...)` CENTERS on every axis while `extrude(sketch, t)` spans
  0..t along the normal — a cut plane guessed from the Box habit lands
  tangent above or below the face and the boolean removes exactly
  nothing. Anchor to faces computed from `bounding_box()`.
- **Shallow sphere caps dive.** A dome cap of base radius r and height
  h needs a carrier sphere R = (r²+h²)/(2h); with h small and r wide R
  explodes (a 12 mm cap 0.1 mm tall rides a 180 mm sphere), and
  `Sphere(R)` CENTERS on its center — the lens tail spikes far below
  the part. Position the sphere so the cap top lands at the target
  height, then split it by the base-top plane and keep only the TOP:
  `cap = split(pos * Sphere(R), bisect_by=Plane.XY.offset(base_top), keep=Keep.TOP)`
  before `+=`; an unsplit lens slices as an unsupported floating fin.
- **Random relief fields must be seeded.** Decorative bump/relief
  fields from `random` need a fixed seed (`rng = random.Random(SEED)`) —
  a reprint reproduces the same surface, and the seed joins the
  constants with a style-comment. Dart-throw placement keeps a rim
  margin (clean edge ring) and a capped overlap factor; gate the result
  on solids==1 (caps fused into the base), min/max Z, and a volume
  between base-only and a sanity ceiling — the orientation probe then
  picks relief-up for free (indentless top, 0 down-facing area).

## What to assert before calling the part verified

- bounding box equals the expectation on each axis (≈0.05 mm tolerance);
- volume is in the plausible range (check against wall thickness × surface
  area, not against hope);
- `part.intersect(mating)` is exactly 0 for every part that merely abuts —
  tangent faces contribute 0 volume; but for a DESIGNED press-fit the gate is
  "at or below the designed interference shell volume", so compute the shell
  (π·(R_out² − R_in²)·depth) and assert against it, never against zero.
- `part.is_valid()` is True.
- Full-assembly audits: write the whitelist of DESIGNED contacts first and
  normalize pair keys before comparing — a naive
  "any intersection > 0 = bug" report floods with designed touches and the
  real collision drowns in the noise.
- Fusion rule: a boss exactly tangent to a hole wall unions into TWO
  solids — overlap it into the hole wall (~0.2 mm/side) and assert
  `len(part.solids()) == 1`.
- Volume-assert slack must be RELATIVE (`>= expected * (1 - 1e-9)`) —
  OCP reports volumes with ~1e-15 noise, so a bare `>=` fails on a
  correct exact cut.
- Probes: to prove holes are coaxial across two parts, show a thin probe
  cylinder along the axis intersects NOTHING in either part, while an
  annulus around the same axis intersects material in BOTH. Get the
  probe's z span wrong and the test lies by design — place probes by the
  parts' real world z ranges.

## Edition scale probes

- All hardware-fit constants are absolute; everything else derives from the
  one master parameter. The smallest edition is found by closed-form bound
  (e.g. an insert flange must rest on the plate: plate depth ≥ flange OD)
  and then verified by a real full-assembly run — closed form alone misses
  what scale does to thin features (hinge axles, wall seams).
- Probe a candidate by sed-replacing the master parameter in a TEMP copy
  of the project module imported from a temp dir — never edit the live
  config for a probe.
