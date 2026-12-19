# First Expedition · current state

**19 December 2026 — design and prototype studies.** The creator preferred Tinwake's command-based 3D flight. The next challenge is to carry that feel into cyberspace. There is no verified integrated First Expedition build here. This repository contains project knowledge, not the game executable or the source for the earlier prototypes.

## What a mining run should feel like

Start inside a personal construct. Locate a reachable system, establish a connection, then fly through its gate. Inside the destination, choose a data formation and approach or orbit it. Lock the target and cast an extraction thread. A fragment separates, digitizes and travels back. It becomes yours only when your hold accepts it. Return home to process the haul. The long-term goal is for player-mined materials to supply replaceable equipment, including the extraction program itself.

The working distinction is **local movement versus network access**. A construct is a system's representation of itself. Being a node describes how it connects to other systems. Flying farther inside one construct does not bypass a missing connection. The glass cube and a focused doorway are design studies, not a fixed appearance for every system. See [Foundations](../Foundations.md) and [Signals](../Signals.md).

## How we got here

| Study | What carries forward | What does not |
|---|---|---|
| First circuit and personal system | Start from activity and relationships; represent whole systems at game scale | No requirement to render individual circuits everywhere |
| First Run / Glassline | Discover, connect, extract, return, process | The flat presentation lost depth and was rejected |
| Threshold | Three-dimensional flight through gates | First-person control is not mandatory |
| Tinwake | Flight orders, camera, target locks and extraction assignments can remain independent | Space theme, blocky graphics, timing and cargo values are not specifications |
| Mining ledger and cargo studies | Test conservation, privacy and interrupted transfers | The original recall, guaranteed delivery and advance reservation examples were superseded by FE-11–13 |

## Next proposed work

Start with the [accounting tests](Verification.md) before integrating visuals. Demonstrate simultaneous extraction, loose recovery and reassimilation in a small Godot study. Then exercise the same behavior through the gate-to-home loop. Preserve the control prototypes. No combat, piracy or manufacturing recipe is required for these tests.

**Questions for the next design conversation:** How should an exact tie between pickup and reassimilation be resolved? What if only part of a fragment fits? How far and how long can an uncollected fragment travel before reassimilation? What if no formation is nearby? These are open, not hidden defaults. See the [decision register](Decisions.md) before proposing changes.
