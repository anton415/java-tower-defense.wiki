# Definition of Done

## An MVP issue is done when

- Its stated player-facing behavior works.
- Its acceptance criteria can be demonstrated in the running game.
- The project still builds and launches through the Gradle Wrapper.
- Existing playable behavior has not regressed.
- Relevant pure game rules have focused tests where tests add confidence.
- A short manual playtest covers the changed flow.
- New controls, rules, or build steps are documented.
- The implementation does not introduce systems outside the MVP scope.
- Temporary limitations are recorded instead of hidden.

## The MVP milestone is done when

- A clean checkout builds successfully from documented instructions.
- The player can start, finish, and restart a complete run.
- The game contains one map with a predefined route and fixed tower spots.
- One enemy type spawns in five finite waves and can reach the base.
- One tower type can be purchased, placed, and used in combat.
- Targeting, shooting, damage, enemy death, and kill rewards work.
- Currency, base health, and wave progress are visible.
- Clearing the final wave produces a win.
- Reducing base health to zero produces a loss.
- The game remains understandable without developer guidance.
- Windows, macOS, and Linux packages include a runtime and pass a launch smoke test.
- All issues assigned to the `MVP` milestone are closed.
- Known limitations and post-MVP ideas are documented.

## What “MVP done” does not mean

Completing the MVP does not require a public Steam release. Store assets, Steamworks integration, achievements, cloud saves, marketing, and signing or notarization beyond basic launch needs can be handled later.

The MVP is complete when it is a small, coherent, distributable game—not when every possible release feature exists.

[Back to Home](Home)
