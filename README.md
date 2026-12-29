# Storage Hall

A storage hall for Minecraft Java 1.21.1, designed to fit a 112 × 112 hole. It is 127 blocks tall and is shared as Litematica schematics.

This branch is the ivory and ink version, with a throne room under the dome. It needs the mods Supplementaries and Biomes O' Plenty.

From top to bottom:

- **Throne room:** three thrones on their own floor under the dome, reached by a spiral staircase around the tree in the middle of the hall. A ladder in the southwest corner of the crossing leads there too.
- **Two storage floors:** 400 item types, sorted by hopper filters into chest banks 5 high. 50 of them are packed into shulker boxes.
- **Armory:** gear chests, enchanting, brewing and a smithy in the middle of the level below.
- **Villager trading hall:** 160 stalls around the armory.
- **Villager supply farms:** 20 automatic rows on the bottom level that make paper, sticks, melon blocks and pumpkins to sell to the villagers.

## What is where

| Folder | What it holds |
| --- | --- |
| `Current version` | The full schematic, a redstone-only schematic of the storage floors, the build guide (written for the supply farm version), the material list, a 3D view and pictures |
| `Current version/Farm rows` | One schematic for each kind of farm row, to build them one at a time |
| `Older versions` | Earlier designs, from the first single floor to the villager supply farms, and the hall with an empty bottom level |
| `Signal down` | Pictures of ways to carry a redstone signal downward |

Start with `Grand Storage Hall build guide.pdf`. Download the `.html` files and open them in a browser to look around in 3D.

## Before you turn it on

- Put the filter items in the hoppers yourself when you build in survival.
- Set the crafter slots and fill the composters in the farm rows by hand.
- Connect your own unloader to the item lift. Feed at most one item every 8 game ticks.

The guide explains each step.

## Constraints

- Modded Fabric 1.21.1 server, played as a normal player: no config changes or operator commands.
- Pistons cannot push chests on that server.

## Testing

The sorter, the trading hall, the farms and the lifts were tested on a 1.21.1 server with Lithium, in the supply farm version. This version was placed on a server with its mods: nothing broke, no spot is dark enough for monsters, and the redstone blocks are the same. Other mods and building it by hand were not tested.

## Other branches

- `orange-froglights`: the hall without a level under the trading hall
- `overseer-ring` and `full-112x112`: a ring of glass pods with an office under the trading hall
- `villager-supply-farms` and `empty-lower-level`: the two versions that are on `main`

## Related

General 1.21.1 build research, including storage and sorter designs, is kept in a separate project: [1.21.1-compatibility](https://github.com/bigvogs21/1.21.1-compatibility).
