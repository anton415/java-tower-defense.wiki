# Gameplay Loop

## Run flow

```text
Start a run
    ↓
Inspect fixed tower spots and available currency
    ↓
Place a tower
    ↓
Start the next wave
    ↓
Enemies follow the predefined route
    ↓
Towers target, shoot, and deal damage
    ↓
Kills grant currency; escaped enemies damage the base
    ↓
Prepare for the next wave
    ↓
Final wave cleared → Win
Base health reaches zero → Lose
    ↓
Restart
```

## Player decisions

The MVP focuses on two understandable decisions:

1. Which fixed spot should receive a tower?
2. Should the player spend currency now or save it for a later placement?

The limited rule set is intentional. Depth should come from placement timing, range coverage, and wave pressure rather than a large number of systems.

## Combat behavior

- Enemies move through an ordered list of map waypoints.
- Each tower periodically looks for an enemy inside its range.
- The initial targeting rule is the nearest valid enemy.
- A shot has a visible result and applies a fixed amount of damage.
- An enemy with no remaining health is removed and awards currency.
- An enemy reaching the base is removed and reduces base health.

## Required feedback

The player should always understand whether a tower spot is available, whether they can afford a tower, which enemy is being attacked, when damage or death occurs, how much currency and base health remain, which wave is active, and why the run ended.

Clarity is more important than visual complexity.

[Back to Home](Home)
