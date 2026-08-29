# MVP Scope

The MVP is the smallest complete version of Java Tower Defense that supports a full run from start to victory or defeat.

## Included

- One handcrafted map and one predefined enemy route.
- Fixed tower placement spots.
- One enemy type and one tower type.
- Five authored waves.
- Tower placement that costs currency.
- Automatic target selection, shooting, damage, and enemy death.
- Currency rewards for defeated enemies.
- Base health reduced by enemies that reach the destination.
- A compact HUD showing currency, base health, and wave progress.
- Clear win and loss states, plus a full restart.
- Basic desktop packaging for Windows, macOS, and Linux.

## Core rules

- Towers can only be built on marked, empty spots.
- A tower is placed only when the player has enough currency.
- Enemies follow predefined waypoints; they do not calculate a route.
- A tower automatically targets the nearest enemy within range.
- Destroyed enemies grant currency exactly once.
- Enemies that reach the base reduce its health and leave the map.
- The player wins after every enemy in the final wave has been resolved.
- The player loses when base health reaches zero.

## Explicitly outside the MVP

- Free-form tower placement, pathfinding, or dynamic paths.
- Additional maps, tower types, enemy types, upgrades, or procedural generation.
- Save systems, accounts, databases, backends, or Spring.
- Entity Component System architecture or a general-purpose engine.
- Networking, multiplayer, or leaderboards.
- Steamworks features such as achievements, cloud saves, or Workshop support.
- Mobile and browser builds, mod support, localization, or controller support.

Small visual and audio improvements are welcome when they make existing gameplay clearer. They should not delay the core loop.

[Back to Home](Home)
