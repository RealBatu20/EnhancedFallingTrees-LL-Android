# Enhanced Falling Trees

## Introduction

Enhanced Falling Trees is a native Android mod for Minecraft Bedrock, built for [LeviLauncher](https://github.com/LiteLDev/LeviLauncher-Android). Chop a supported tree and watch the connected trunk and canopy tip over together instead of breaking the trunk one block at a time.

> **Only standard trees are supported. Custom-built or add-on trees that mix in extra block types are not supported.** The mod recognizes some vanilla attachments, such as bee nests and beehives.

## Features

- **Whole-tree harvesting:** Collect connected vanilla logs and eligible leaves in one cut. Leaves are matched to their tree species so nearby trees are less likely to lose their canopy.
- **Falling animation:** The trunk and captured foliage move together. The visual fall stops at the first solid terrain contact detected for the trunk. This is an animation, not physics that damages entities or pushes blocks.
- **Vanilla textures, lighting, and drops:** Animated blocks use Bedrock’s textures and client lighting. Harvested blocks use the game’s loot rules and drop at their original positions.
- **Other supported plants:** Includes crimson and warped stems and canopies with supported vanilla attachments, plus optional falling cactus.
- **Tool options:** Choose whether to require an axe or paxel, and whether durability is charged for each trunk block.

## Settings

Open **Enhanced Falling Trees** in the LeviLauncher in-game Mod Menu. You can toggle the axe/paxel requirement, mixed tree species, cactus support, and per-block tool durability. You can also adjust the maximum logs (1–200), minimum tree height (1–32), leaf search distance (0–7), and how long the fallen tree stays visible (0–60 seconds; 0 uses the original timing). Use **Reset all settings to default** to restore the defaults.

## System Requirements

| Item | v1.9.0 |
| --- | --- |
| Platform | Android 9 or newer, 64-bit ARM (`arm64-v8a`) |
| Launcher | LeviLauncher Android 1.7.3 with its bundled Preloader for the new profile |
| Minecraft Bedrock | Exact 1.26.70.3 build; retained 1.26.66.1 profile |
| World type | Solo local worlds. Multiplayer and dedicated servers are not supported. |

The mod checks the game’s exact build ID before activating. The launcher may let you import it on other 1.26 builds, but that does not make those builds compatible. The supplied v1.9.0 build notes record offline validation for 1.26.70.3; the retained 1.26.66.1 profile was not rechecked for this release.

## Installation

1. Install a supported Minecraft build in LeviLauncher Android.
2. Install from **LeviMC** once the listing is available, or download `EnhancedFallingTrees_1.9.0.levipack` from the [GitHub release](https://github.com/RealBatu20/EnhancedFallingTrees-LL-Android/releases/tag/v1.9.0) and import it through the launcher’s mod manager.
3. Enable **Enhanced Falling Trees** and test it in a backed-up solo world. Break a log near the base of a standard tree.

## Showcase

![A cherry tree mid-fall on a rainy hillside in Minecraft Bedrock](./docs/showcase/cherry-tree-falling.jpg)

## Compatibility & Troubleshooting

If a tree doesn’t fall, first try an unmodified vanilla tree with an axe in a solo world. Check the exact Minecraft and launcher versions and the axe, minimum-height, and maximum-log settings. The fall does not simulate gravity, impact damage, rolling, or buoyancy. **Split Trees** is not included in this release.

## Credits & Acknowledgements

- [addavriance](https://github.com/addavriance): Original [EnhancedFallingTrees for Java Edition](https://github.com/addavriance/EnhancedFallingTrees).
- [RealBatu20](https://github.com/RealBatu20): LeviLauncher Android port.

## Contact

[Report issues on GitHub](https://github.com/RealBatu20/EnhancedFallingTrees-LL-Android/issues). Include your exact Bedrock and LeviLauncher versions, the tree type, and any relevant `EnhancedFallingTrees` log lines.

## License

[MIT](./LICENSE), as included with the release.
