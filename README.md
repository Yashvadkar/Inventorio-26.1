# Inventorio for Minecraft Java 26.1 — test summary

This unofficial report summarizes local tests of an experimental adaptation of [RubixDev/Inventorio](https://github.com/RubixDev/Inventorio). The upstream project declares All Rights Reserved. This repository contains test results only.

**Dedicated multiplayer and live deployment remain unverified.** All gameplay tests used disposable worlds.

## Test environment

Minecraft Java 26.1 (DataVersion 4786), Java 25, Fabric Loader 0.20.1 and Fabric API 0.144.3+26.1.

## Results

| Test | Outcome |
| --- | --- |
| Headless GameTest with simulated players | 36 checks passed, including recovery after saving during automatic tool use. |
| Rendered client with an integrated server | 50 safety checks and 19 gameplay checkpoints passed, covering death and respawn with both keepInventory settings, Nether travel, crafting and full inventories. |
| Two rendered clients on the same computer | The guest reconnected after a timeout during a hand swap. Hand contents, stored items and settings were restored. |
| Modded client with a Fabric host without Inventorio | The guest joined with vanilla inventory intact. Extra inventory features stayed inactive. |

During mining and combat, automatic tool selection left the other eight hotbar slots unchanged. The inventory features required matching support on both client and host.

## Limitations

An earlier run recorded three inventory count mismatches after Nether travel. The cause remains unresolved. The latest run passed with the window in the background and the drop key unbound.

The End round trip used game methods directly. Walking through the portal and viewing the credits remain untested. These results do not establish compatibility with existing saves, third-party mods or sustained network latency, or full feature parity with the upstream project.
