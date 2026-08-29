# Project Overview

Java Tower Defense is a minimalist retro game about making a few clear placement decisions and surviving a short sequence of waves. It is desktop-first and intended to become a small, distributable game that can later be prepared for Steam.

## Player experience

The player sees one compact map, a fixed route, and a handful of marked tower spots. Currency is limited, so the meaningful choice is where and when to place the single available tower type. Towers fight automatically; the player succeeds by covering the route well enough to keep enemies away from the base.

A complete run should be understandable without developer guidance and short enough to replay while balancing the game.

## Project goals

- Build game-development skills through visible vertical slices.
- Keep the game runnable after every issue.
- Reach a complete win-or-lose loop early.
- Favor simple, traceable Java code over framework-heavy architecture.
- Produce self-contained builds for Windows, macOS, and Linux.
- Keep later Steam distribution possible without making Steamworks part of the MVP.

## Delivery mindset

This is a learning project with a shipping constraint. Learning comes from completing player-facing systems, testing them together, and packaging the result—not from creating a general-purpose engine first.

New ideas belong after the MVP unless they are required to make the existing loop understandable or runnable.

[Back to Home](Home)
