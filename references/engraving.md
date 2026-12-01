# Engraving text on panels (boolean discipline)

## Words, not letters

- Engrave whole WORDS, one `Text(word)` per row — `Text` draws its glyph
  centered at the plane origin, so letter-by-letter placement without
  explicit offsets stacks every letter on the row center and the assert
  reads it as a partial boolean. Give each row its own offset via
  `Pos(0, y, 0)` chained after the plane.
- Typography constants are RELATIVE, in keep-with-edition style: kegel =
  `scale * units`, row pitch and side drift as kegel multipliers,
  engrave depth as a wall fraction (`WALL_T / 3`) — one edition change
  rescales the whole plate.

## Booleans

- Never start a cut solid ON the panel surface: a cut face coplanar with
  the engraved face makes the subtract flaky (words randomly half-cut
  between runs). Raise the sketch ~0.2 above the face and over-travel the
  extrude by the same amount — the pocket depth is unchanged, but no two
  boolean faces coincide.
- Anchor cutter bodies to the panel's REAL face, computed from the shape:
  `extrude(sketch, t)` spans 0..t along the normal, but `Box(...)`
  CENTERS on every axis (z spans ±t/2) — a cut plane guessed from the
  Box habit lands tangent above or below the face and the boolean
  removes exactly nothing. Read the face offset from
  `bounding_box()` or anchor the sketch on the face plane by construct.
- SIGN RULE (session-stepped lesson): the panel extrudes AWAY
  from the reader (`extrude(sketch, -WALL_T)` from the XY plane) and the
  word cutter reaches INTO the body from the same face
  (`extrude(word_sk, -depth)`). Building the panel toward +Z and cutting
  with a +amount puts the glyph cap's face inside the material — the
  visible pocket floor reads mirrored, and no rotation fixes chirality.

## Flat domain, then rotate

- Text-cut booleans outside the flat XY domain (standing panels built on
  YZ/XZ planes, or a mixed-height sketch compound extruded as one) run
  NONdeterministically in 0.13: a run may remove 75-88% of the expected
  depth, occasionally thousands of times too much volume. Build the panel
  FLAT, engrave in the flat domain (where glyph-area volume checks have
  matched exactly), then rotate the finished solid standing with one rigid
  rotation — a rigid transform cannot reopen finished booleans. Find the
  mapping numerically: brute-force `Rot(x,y,z)` over {-90,0,90,180}^3,
  compare each candidate's transformed axis vectors against the required
  normal/reading/up mapping, and hardcode the Euler triple that matches.

## Gates

- Gate every engraved word by volume, not by eye: expected removal =
  `sum(f.area for f in Text(word, ...).faces()) * depth`, assert per word
  against a 0.9 factor. A word the boolean silently dropped then fails the
  build instead of shipping.
- Do not trust a single oblique wireframe vision pass to catch missing
  letters — thin dashed line-art of glyphs is unreliable, and a view
  projected EXACTLY along the panel normal collapses stacked rows into
  one superimposed line; judge words from the as-printed flat render
  plus the volume assert.
