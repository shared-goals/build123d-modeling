# build123d-modeling

**Hermes Agent skill: parametric CAD with build123d** — the agent
models, you approve each step. No 3D program is opened in the process.

## How a session goes

1. **You invoke the skill** with a picture of what to make and/or a few
   words describing it.
2. **The agent does nothing yet.** It goes to the official build123d
   docs, examples and challenges, researches how to model the thing,
   and answers with a text plan: the steps, the functions, and direct
   links to the pages it actually read.
3. **You approve the plan.** Then it builds one primitive per step and
   shows the result in several projections after each step — and waits
   for your explicit go before the next one.
4. **Verification is headless and numeric**: real build123d runs with
   bbox / volume / intersection gates per mating pair. An STL without a
   geometry run is a guess; a shaded render is not evidence.
5. **Hand-off to print**: STL, constants table with sources and print
   settings go to the companion
   [kobra-s1-printing](https://github.com/shared-goals/kobra-s1-printing)
   skill for slicing, bed layout and printer drive.

## What the skill enforces

- **Measured first** — every constant is a named parameter with a
  source comment; caliper beats datasheet; published measures before
  invention.
- **Docs first** — official references consulted before any builder
  code, with an applicability report and clickable citations.
- **Layered modules** — one importable side-effect-free module:
  hardware constants → master size + scale → ratio tolerances →
  derived values → pure `create_*()` builders → assembly → plate.
- **Headless verification** — uv-provisioned build123d + OCP wheels,
  numeric gates, honest hidden-line views.
- **Printed-round calibration** — hole shrink remeasured per round,
  fit classes with distinct gates.
- **Stepped protocol** — full draft plan approved before step 1; one
  primitive per step, one render per step, explicit go between steps.

## Install

Any agent that reads `SKILL.md` files can use this skill. For Hermes
Agent:

```bash
git clone https://github.com/shared-goals/build123d-modeling \
  ~/.hermes/skills/3d/build123d-modeling
```

## Details

- [SKILL.md](SKILL.md) — the skill itself: session order, workflow
  rules, reference pages, related projects.
- [docs/worked-example.md](docs/worked-example.md) — a real pass of the
  flow: the flame-dither cover and fire plate of the
  [Cassis](https://github.com/bongiozzo/Cassis) lamp, from a one-line
  prompt to gated STLs.
- MIT — see [LICENSE](LICENSE).
