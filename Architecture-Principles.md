# Architecture Principles

The architecture exists to support this game. The project is not intended to become a general-purpose engine.

## Keep the current feature simple

- Implement only abstractions required by current gameplay.
- Prefer a small concrete class over an interface with one implementation.
- Introduce reusable structures after a real second use case appears.
- Keep gameplay values together and easy to tune.
- Avoid dependency injection frameworks, service locators, and event buses.

## Maintain clear responsibilities

A small initial structure is enough:

- the application class owns screens and high-level lifecycle;
- the game screen coordinates one active run;
- the game world owns session state and updates;
- enemies, towers, projectiles, and tower spots own their local state;
- rendering reads game state without defining game rules;
- input translates player actions into explicit game commands.

Exact names may change, but ownership should remain easy to trace.

## Keep state predictable

- Use one source of truth for currency, base health, wave state, and run outcome.
- Change gameplay state during the update loop.
- Remove defeated or escaped enemies in a controlled step.
- Keep rendering separate from state mutation where practical.
- Handle unusually large frame times so the simulation remains stable.

## Use predetermined content

- Represent the enemy route as ordered waypoints.
- Represent tower spots as fixed map positions.
- Keep the first map and wave definitions straightforward.
- Do not add pathfinding for a route that never changes.
- Do not build a content pipeline before the first content set needs one.

Every issue should add behavior that can be seen or played. Keep the main branch runnable and prefer a basic end-to-end implementation before polishing one subsystem deeply.

Spring, databases, ECS, networking, and premature engine architecture remain outside the project scope.

[Back to Home](Home)
