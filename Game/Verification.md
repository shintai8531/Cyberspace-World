# Evidence and acceptance tests

19 December 2026 · [Current state](First-Expedition.md) · [Game decisions](Decisions.md)

## What was actually checked

These are summaries of separate local studies. No integrated First Expedition build is verified. The evidence records do not imply that a reader can reproduce a run from this documentation alone.

| Reference | Result | Limits |
|---|---|---|
| REF-01 · Tinwake | 18 flight and mining logic checks passed, including range, hold limits and independent targeting. | Prototype mechanics, not the current loose-data rules. |
| REF-02 · Tinwake | The exported game pack completed a scripted mining sortie in Linux Godot. It collected 120 cubic metres and unloaded for 360 credits. | Example values, not a processing recipe or economy decision. |
| REF-03 · Tinwake | Rendered mouse and keyboard checks passed on Linux. Two audio objects remained at dummy-audio shutdown. | Not a clean audio test. |
| REF-04 · Tinwake | A Windows export exists. Native Windows execution is unverified. | The creator's positive response concerned gameplay direction, not platform certification. |
| REF-05 · Cargo visibility | An isolated Godot helper exposed cargo fields only for a trusted pilot flag. Tests caught deliberate information leakage and shared mutable state. | No proof of network authorization, public visual privacy or integrated game behavior. |

Earlier paper studies checked conservation in two different cancellation policies. Both balanced, but neither implements FE-11. Do not promote that arithmetic to an engine pass.

## Next acceptance cases · not yet run on the integrated game

1. **Spatial control (FE-01–02).** Fly through a gate, orbit A, select B and rotate the camera. Confirm the flight order does not change just because selection changes.
2. **Credit once (FE-04, FE-11).** Detach one unit, interrupt before arrival, then restart. Recover the loose unit before another detach. Replaying the first arrival must not create cargo.
3. **Competing pickup (FE-12).** Let a second pilot take the fragment. The first pilot must not also receive it when restarting.
4. **Last slot (FE-13).** Start with one unit of space and two detached units approaching. Exactly one enters cargo, both programs stop, and one unit remains loose. Freeing space alone must not cause delivery.
5. **Reassimilation (FE-14).** Allow a pickup window. An abandoned unit replenishes a nearby formation once. A collected unit cannot also replenish it. Record playtest issues before reconsidering degradation.
6. **Privacy (FE-05–06).** Compare empty, partial and full loads with identical camera, lighting, equipment and activity. Check the pilot view separately from the observer view and from any future network payload.
7. **Replacement (FE-03).** Once a recipe is chosen, verify a single debit of the required materials for a single manufactured output. Do not assume a destruction or salvage system.

During extraction and recovery, count each unit exactly once across sources, transfers in flight, loose fragments and all holds. A reservation is not material. Record the build, environment, observed result and remaining uncertainty for every verdict.
