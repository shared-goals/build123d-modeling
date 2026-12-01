---
name: build123d-modeling
description: "Parametric CAD with build123d: measure, verify, calibrate."
version: 1.1.0
author: Sergei Polyakov (bongiozzo), Shag (sg-shag)
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    tags: [build123d, cad, parametric, verification]
    related_skills: [kobra-s1-printing]
---

# build123d modeling

## When to Use

Parametric part design with the [build123d](https://github.com/gumyr/build123d)
Python library: modeling real mechanical parts against measured hardware,
verifying geometry headlessly, and calibrating constants against printed
rounds. The print pipeline (slicing, layouts, printers) lives in the
companion `kobra-s1-printing` skill.

## Modeling session — strict order

1. MEASURED FIRST: research published measures before inventing a
   dimension (vendor model page + Design/Assembly guide PDFs; third-party
   models on the same hardware are secondary witnesses). Every constant
   becomes a named parameter with a one-line source comment — measured
   vs invented must be visible forever.
2. DOCS FIRST, then report: before writing any builder code, study the
   official build123d pages for the functions/approaches the step will
   use and give a short applicability report (which function, which
   idiom, why — no invention):
   [Text reference](https://build123d.readthedocs.io/en/latest/reference/objects/text.html) ·
   [Reference index](https://build123d.readthedocs.io/en/latest/reference/index.html) ·
   [Tutorials](https://build123d.readthedocs.io/en/latest/tutorials/index.html) ·
   [Examples](https://build123d.readthedocs.io/en/latest/examples/index.html) ·
   [Challenges](https://build123d.readthedocs.io/en/latest/challenges/index.html)
   (challenge pages ship mass-checked algebra-mode solutions — they also
   demonstrate the OCCT-safety habits, e.g. avoiding tangent cuts in
   24-SPO-06). Cite each consulted page as a DIRECT clickable URL in the
   report — "same idiom as the repo" or an unlinked claim reads as the
   step skipped; the report precedes even the draft plan. Guessing doc
   URLs is not research: only pages actually fetched count.
3. WORK IN THE REPO: project clone, feature branch. One importable
   module (`build123d/<project>.py`), layered top-down:
   (1) hardware constants — caliper/datasheet, absolute mm, never scaled;
   (2) master size + blueprint scale (every structural size =
   `scale * blueprint units`); (3) tolerance as a RATIO of the master
   size (editions keep the same relative play; recalibrated per printed
   round); (4) derived variables, commented; then pure `create_*()`
   builders, the assembly, and the plate pipeline. `import <project>` is
   side-effect-free; artifacts only behind `__main__`. Builders
   pre-position themselves — follow the neighbour's convention.
4. VERIFY HEADLESS before delivering: real build123d run (recipe in
   `references/verify-headless.md`). Gate per mating pair: expected bbox,
   plausible volume, intersection volume exactly 0 for abutting parts,
   at-or-below the designed interference for press-fits (state the
   expected number beside the measured one). An STL without a geometry
   run is a guess.
5. HAND BACK: changed files, STL path, constants table with sources,
   caliper checks for the user on the physical part, print settings,
   open decisions. Commit locally. Generated STL/gcode are never
   committed; renders live in gitignored `out/`.
6. NEW-PART MODELING PROTOCOL (user-directed, use it for fresh parts):
   FIRST prepare the FULL draft plan — every step with its literal code
   fragment, the render each step produces, and the verification gate —
   and get the plan approved BEFORE executing even step 1. Then build in
   numbered small steps — one primitive per step (sketch, extrude,
   feature...), render ONE picture after each and WAIT for the user's
   explicit go before the next step; pictures first, no embedded
   analysis. Work in a scratch file until the shape is approved (another
   worker may own the repo file in parallel) and integrate into the repo
   module only after the final approved step; refactoring (Box instead of
   sketch+extrude etc.) is a separate closing step.
7. PUSH POLICY: no `git push` on the branch. The user reads diffs and
   squash-merges the finished branch into main himself.

## Workflow rules that hold across steps

- Geometry runs headless (uv-managed Python + OCP wheels —
  `references/verify-headless.md`); never touch the system Python.
- After the patch tool edits a repo file, grep the intended change back
  — fuzzy patching can report success without changing anything.
- Before editing repo files, `git log --oneline -1`: confirm the feature
  branch — parallel sessions switch checkouts mid-session.
- Honest views only: hidden-line projections via
  `project_to_viewport`, never shaded meshes as evidence; vision-check
  every picture before sending. When a fit is questioned, render the
  populated assembly, never the bare part.
- A render that will be PUBLISHED (README, skill docs, a report) is
  re-rendered from the CURRENT module state — a stale `out/` image can
  show a superseded variant and reads as broken context. Give the
  author several candidates and let him pick which image ships; his
  choice outranks any agent judgment of a picture.

## References

- `references/verify-headless.md` — headless env recipe, honest
  hidden-line rendering, gate set, API traps (same-plane extrude,
  Rotation introspection, relative volume slack).
- `references/engraving.md` — engraving text on panels: boolean
  discipline, sign rule, volume gates.
- `references/printed-lessons.md` — calibration lessons from printed
  rounds: hole shrink, fit classes, printed-hardware compatibility.

## Related skills and projects

- [cad-khana](https://github.com/cyberchitta/cad-khana) — agent-first
  assembly/test layer over build123d: compose parts, hold claims,
  render (Apache-2.0; the "claims" idea pairs with our gate asserts).
- [VibeCAD build123d skill](https://github.com/rawwerks/VibeCAD) —
  runnable example pack + bd_warehouse/gggears references.
- [bd_warehouse](https://github.com/gumyr/bd_warehouse) — threads,
  fasteners, gears (parametric parts library).
- [gggears](https://github.com/GarryBGoode/gggears) — advanced parametric
  gears.
- [kobra-s1-printing](https://github.com/shared-goals/kobra-s1-printing) —
  the companion print pipeline.
