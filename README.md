<p align="center">
  <img src="assets/social.png" alt="AurumAC — Anticheat banner" width="100%">
</p>

# AurumAC — Anticheat

In-house anticheat: 31 checks, per-client thresholds and a verdict engine.

| Status | Year | Role |
|---|---|---|
| In development | 2026 | Creator |

## About

AurumAC is the anticheat built for AurumMC, designed to replace third-party tools over time. It has three parts: a pure Java core engine with no runtime dependencies, a NeoForge sensor mod that reads network packets read-only, and a Bukkit plugin that acts on the verdicts.

The sensor queues every packet it sees, the main thread drains the queues once per tick, and the engine runs the checks for each player on that player's own worker thread. Each flag adds to a violation level, and the engine turns the total into a verdict: a staff alert, a setback, a punishment or a case.

Thresholds are set separately for each client profile: native Java, Java through ViaProxy, and Bedrock through Geyser. A validator rejects any value stricter than the physics allows. Calibration and replay tools support tuning and the review of false flags.

## Highlights

- 31 checks in five categories: movement, combat, world, inventory and dupe
- Three client profiles with their own thresholds: JAVA, VIA and BEDROCK
- Read-only packet sensor, and a core engine with no runtime dependencies
- Verdicts become staff alerts, setbacks, punishments and cases
- Calibration and replay tooling, plus false-flag controls
- Dashboard sync with the AurumMC website

## Stack

- Languages: Java
- Tools: Java, NeoForge, Bukkit, ViaProxy, Geyser, Floodgate

## Previews

![AurumMC server world](previews/cover.webp)

## Notes

The source code is private. This repository is a showcase: a description, the feature list, the stack and screenshots.

---

More projects on the [GitHub profile](https://github.com/mattiaemolo).
