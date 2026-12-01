# Printed-round calibration and design lessons

Lessons from physical prints of parametrically designed parts. The fit
philosophy: measurement first, ONE ratio-derived play constant per fit
class, and hardware compatibility decides who adapts.

## Measured constants and the shrink algebra

- Hardware anchors on the CALIPER (a lamp puck measured 59.47 vs the
  datasheet's 59), not on the datasheet alone.
- Printed holes run undersize, and the shrink must be REMEASURED on the
  current print round — it is printer/setting specific and does NOT
  carry between rounds or scale with CAD (same printer, three rounds of
  the same hole: crimps 0.25, 1.16, 0.14). Pooling a worst-case crimp
  from an old round ships an over-loose pocket.
- The algebra is exact: printed play over the fitted hardware equals the
  CAD play by construction (printed hole = CAD − shrink), so
  `POCKET_D = REAL_D + TOL_F + SHRINK_F` — the play constant IS the one
  ratio-derived tolerance; if a future round needs a different play for
  a different fit, split it into an explicit new named constant, never a
  duplicate in disguise.

## Fit classes and tolerance coverage

- Two fit classes, two gates: DROP-IN parts add the tolerance to the
  REAL measured piece (caliper, not datasheet) — gate is collision
  exactly 0. PRESS-FIT parts subtract interference — gate is at-or-below
  the designed interference shell. Never mix sign conventions in a part
  family. Tolerance lives in ONE ratio-derived constant applied to all
  play-class fits; raise the constant, do not patch per mate.
- After a tolerance refactor, audit every MATING PAIR for tolerance
  coverage: a mate dimensioned to the bare master size stays
  zero-clearance while its neighbours gained play.
- When a printed round proves a fit loose, adapt the NOT-yet-accepted
  part to the printed hardware (enlarge the mating piece to fill the
  printed slot) instead of changing the slot dimensions — narrowing
  slots orphans every already-printed part that mates with them and
  forces a full reprint cascade. Split the constants if the strategies
  differ per fit: one play value for fresh-printed pairs,
  printed-hardware compatibility for pairs mating with existing parts.

## Design lessons

- A headless verify cannot see assembly ORDER: walk the physical
  sequence in the design — what enters first, what blocks what, how the
  cable travels.
- Retention is physics, not tolerance: a loose part in a larger opening
  falls through; give it a mechanical seat (lip, rim).
- Printed-in-place joints (a latch seated inside another printed body)
  fuse even with nominal clearance; reprint the rotating piece as a
  separate part before growing clearances.
- A small printed lever (a few mm of shoe or arms) is a fragile part in
  its own right: it snaps in normal handling even when it survives the
  print. When a printed sub-mechanism breaks, do not iterate a third
  shape or clearance pass — drop the mechanism: a static feature fused
  to the main body (a knob, a boss) does the same job and deletes the
  whole family of constants behind the moving parts.
- Vendor presets leak defaults (auto-brim): pin `--brim-type no_brim`
  and verify in the gcode config block. Check whether a brim is
  MODELLED into the part before adding a slicer brim.
- A notch/chase that must reach a fitting face starts ABOVE a
  full-circle bottom pad (~1 mm / 5 layers) — the first slices print a
  whole ring, and the short notch roof bridges.
- Generated files (STL/gcode) are never committed — the rule lives once,
  in the hand-back step; the repo keeps code and README only.
