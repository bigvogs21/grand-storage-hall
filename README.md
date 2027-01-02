# Storage Hall

A storage hall for Minecraft Java 1.21.1, designed to fit a 112 × 112 hole. It is 127 blocks tall and is shared as Litematica schematics.

The current version is ivory and ink, with a throne room under the dome. It needs the mods Supplementaries and Biomes O' Plenty.

![The hall from outside](Current%20version/Pictures/outside.png)

From top to bottom:

- **Throne room:** three thrones on their own floor under the dome, with a balcony around it. No stairs or ladder lead there.
- **Two storage floors:** 400 item types, sorted by hopper filters into chest banks 5 high. 50 of them are packed into shulker boxes.
- **Armory:** gear chests, enchanting, brewing and a smithy in the middle of the level below.
- **Villager trading hall:** room for 160 stalls around the armory. The stalls are a separate schematic.
- **Villager supply farms:** room on the bottom level for 20 automatic rows that make paper, sticks, melon blocks and pumpkins to sell to the villagers. The rows are a separate schematic.

## What is where

| Folder | What it holds |
| --- | --- |
| `Current version` | The full schematic, its material list, a 3D view and pictures |
| `Current version/Separate parts` | The hall split into 14 schematics that share one anchor block |
| `Current version/Farm add-ons` | The farm rows: all of them, one file per kind, and single rows to place anywhere |
| `Current version/Villager trading add-ons` | The villager stalls: all 160, or one side at a time |
| `Older versions` | Earlier designs, from the first single floor to the villager supply farms and the spiral staircase |
| `Signal down` | Pictures of ways to carry a redstone signal downward |

The [build guide](Older%20versions/6%20Villager%20supply%20farms/Grand%20Storage%20Hall%20build%20guide.pdf) was written for the supply farm version. Its steps for the sorter, the farms and the villagers still help, but the looks and the materials have changed. Download the `.html` files and open them in a browser to look around in 3D.

## Placing the separate parts

![All parts](Current%20version/Separate%20parts/All%20parts.png)

1. Put one gold block at the bottom north-west corner of the hole: lowest layer, smallest x and smallest z.
2. Load a part in Litematica and set its placement origin to the coordinates of that block. Do not rotate or mirror it.
3. Use the same origin for every other part, for the full hall and for the add-ons that go inside it.
4. At the very end, replace the gold block with a blackstone tile.

Parts 01 to 12 together are the whole hall. Parts 13 and 14 are the villager stalls and the farms, the same as the "all" files in the add-on folders. Part 07, the storage system, works by itself, so it can be built and tested first.

## Before you turn it on

- Put the filter items in the hoppers yourself when you build in survival.
- Set the crafter slots and fill the composters in the farm rows by hand.
- Connect your own unloader to the item lift. Feed at most one item every 8 game ticks.

The guide explains each step.

## Constraints

- Modded Fabric 1.21.1 server, played as a normal player: no config changes or operator commands.
- Pistons cannot push chests on that server.

## Testing

The current hall was placed on a 1.21.1 server with its mods: nothing broke and no spot is dark enough for monsters. Every sorted item type was sent through the sorter, and every item reached the right chest. The storage system part passed the same test by itself. The trading hall, the farms and the lifts were tested in the supply farm version. Other mods and building it by hand were not tested.

## Other branches

- `orange-froglights`: the hall without a level under the trading hall
- `overseer-ring` and `full-112x112`: a ring of glass pods with an office under the trading hall
- `villager-supply-farms` and `empty-lower-level`: two earlier versions, also in `Older versions`
- `throne`: the version with the spiral staircase, also in `Older versions`

## Related

General 1.21.1 build research, including storage and sorter designs, is kept in a separate project: [1.21.1-compatibility](https://github.com/bigvogs21/1.21.1-compatibility).
