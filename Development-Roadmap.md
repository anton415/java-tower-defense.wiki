# Development Roadmap

The `MVP` milestone is a sequence of small playable increments. Each issue should add a visible behavior and leave the game runnable.

## 1. Desktop foundation

- Bootstrap Java, libGDX, Gradle, and LWJGL3.
- Open a desktop window and render a retro-scaled playfield.
- Add the map, route, base, and fixed tower spots.

**Playable result:** the game launches and displays the complete play area.

## 2. Enemy pressure

- Spawn the first enemy.
- Move it through predefined waypoints.
- Remove it at the destination.

**Playable result:** the map's threat is visible from spawn to base.

## 3. Player agency

- Make fixed tower spots selectable.
- Allow the single tower type to be placed.
- Add starting currency and tower cost.

**Playable result:** the player makes a meaningful placement decision.

## 4. Combat and rewards

- Add range, target selection, fire timing, and visible shots.
- Apply damage, remove defeated enemies, and grant currency.

**Playable result:** a placed tower can stop an enemy and fund another placement.

## 5. Waves and outcomes

- Add five finite waves and wave progress.
- Add the compact HUD and base health.
- Detect victory and defeat, then support a full restart.

**Playable result:** the game supports a complete replayable run.

## 6. Shipping baseline

- Improve only the feedback required to understand the game.
- Confirm build and launch instructions from a clean checkout.
- Produce and smoke-test desktop packages for Windows, macOS, and Linux.
- Document known limitations and post-MVP opportunities.

**Playable result:** another person can download, launch, understand, and finish the MVP.

## After MVP

Follow-up work should be chosen from playtest evidence. Candidates include more content, balancing, settings, audio polish, Steamworks integration, achievements, and store preparation. None are prerequisites for closing the MVP milestone.

[Back to Home](Home)
