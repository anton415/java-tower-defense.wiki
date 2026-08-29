# Technical Stack

## Core stack

- **Language:** Java, using one LTS version pinned by the build.
- **Game framework:** libGDX.
- **Desktop backend:** LWJGL3.
- **Build:** Gradle Wrapper committed to the repository.
- **Planning:** GitHub Issues and the `MVP` milestone.

The initial project needs only two application modules:

- `core` for shared game code and rules;
- `lwjgl3` for desktop startup and platform configuration.

Android, iOS, browser, backend, and server modules are not needed.

## Rendering and assets

- Use a small logical resolution and scale it cleanly for larger windows.
- Use nearest-neighbor filtering for a crisp minimalist retro look.
- Keep the first asset set small, consistent, and predictably organized.
- Temporary programmer art is acceptable while a feature is being proven.

## Testing

Focused automated tests are most useful for pure rules such as currency changes, damage and health, wave completion, and win or loss conditions. Rendering, input, and the complete game flow also need short manual playtests. The goal is confidence, not a large test framework.

## Desktop packaging

Release packages should:

- launch without requiring the player to install Java separately;
- be produced separately for Windows, macOS, and Linux;
- include only the files required to run the game;
- remain compatible with a later Steam depot layout.

Steam SDK integration is not required for the MVP. Native packaging and launch verification come first.

[Back to Home](Home)
