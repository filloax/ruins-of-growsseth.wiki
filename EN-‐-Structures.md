Note: The structures that spawn in the Growsseth preset are the exact sames that appeared in the original Twitch series (they spawn at the same coordinates too), and as such the diaries will be different (and some fixes might be missing) from the updated versions that spawn everywhere else.

## Researcher's Tent

![researcher_tent](https://github.com/filloax/ruins-of-growsseth/assets/86307814/0836f9a0-2833-42c9-8429-ddfa6ebf2ba9)

This is where the researcher spawns, and the mod's story unfolds.

Created by Vovalcool.

<details>
<summary>Biomes</summary>

```json
"#c:is_forest",
"#c:is_hill",
"#c:is_jungle",
"#c:is_plains",
"#c:is_savanna",
"#c:is_snowy_plains",
"#c:is_taiga",
"minecraft:ice_spikes"
```
</details>

<details>
<summary>Loot</summary>
Chest under the tent: 0-1 empty maps, 2-6 pieces of paper.
</details>

<details>
<summary>Technical Info</summary>
The donkey can't die while it's inside the tent and the researcher is nearby, since it would have been hard to manage dialogues about its death, and creepers exploding inside the tent deal no damage to both blocks and entities, for similar reasons.
</details>

<details>
<summary>Spoiler</summary>
There's a secret the researcher wants to keep hidden...
</details>

<br><br>



## Cave Camp

![cave_camp](https://github.com/filloax/ruins-of-growsseth/assets/86307814/abf0d487-5da3-439c-8e0e-af2dd12ee77d)

The least complex structure, initially designed as a tutorial for the gamemaster mode.

It teaches that mushrooms grow in the dark and that lava can be collected in cauldrons and used to fuel furnaces.

Created by Reivaxelain.

<details>
<summary>Biomes</summary>

```json
"minecraft:dripstone_caves"
```
</details>

<details>
<summary>Loot</summary>
1-2 mushroom stews, 2-3 bowls, 4-9 brown mushrooms, 4-9 red mushrooms, 3-6 raw iron, 3-6 raw copper, chance for the disc "Sega di Niente" or a fragment for the disc "Ballata del Respawn".
</details>

<br><br>



## A Banner

![marker](https://github.com/filloax/ruins-of-growsseth/assets/86307814/a9e2fb64-5dd7-46db-8fe3-f8bd94ac959a)

It's exactly what it looks like, a signaling banner and nothing more.

It doesn't spawn naturally; it's intended to be used in gamemaster mode to mark entrances from which players can reach the cave camp.

<br><br>



## Golem Forger House

![golem_house](https://github.com/filloax/ruins-of-growsseth/assets/86307814/8884d8fd-43f1-4d71-bacd-f5aec15e8e8a)

Villagers have to build golems somewhere. These workshops (some more practical than others) spawn along with other houses in villages.

They teach the player how to build iron golems, with chests containing enough materials to craft the missing blocks and a couple of shears to use on the pumpkins outside to use them as heads.

Each variant also has a version that spawns in zombie villages.

The Researcher also sells maps to these, altough they are not standalone structures.

Created by Reivaxelain.

<details>
<summary>Loot</summary>
Normal houses: 1 pair of shears, 18 iron ingots, 3-8 pumpkin seeds, 1-4 pumpkin pies.

Zombie houses: 0-1 pair of shears, 2-6 iron ingots, 0-3 pumpkin seeds.

In both versions: chance for the disc "Elogio a Padre Mammonk" or a fragment for the disc "Ballata del Respawn".
</details>

<details>
<summary>Notes and /locate</summary>

Being a village house and not a structure in itself, it can't be found with /locate as usual. If you want to find it with commands, you can use the[`/glocate`](https://github.com/filloax/ruins-of-growsseth/wiki/EN-%E2%80%90-Mod-commands#glocate) command, with one of these IDs:

| House ID                                               | ID of the village to search for |
| :----------------------------------------------------- | :------------------------------ |
| `growsseth:village/plains/plains_golem_house`          | `minecraft:village_plains`      |
| `growsseth:village/plains/plains_golem_house_zombie`   | `minecraft:village_plains`      |
| `growsseth:village/desert/desert_golem_house`          | `minecraft:village_desert`      |
| `growsseth:village/desert/desert_golem_house_zombie`   | `minecraft:village_desert`      |
| `growsseth:village/taiga/taiga_golem_house`            | `minecraft:village_taiga`       |
| `growsseth:village/taiga/taiga_golem_house_zombie`     | `minecraft:village_taiga`       |
| `growsseth:village/snowy/snowy_golem_house`            | `minecraft:village_snowy`       |
| `growsseth:village/snowy/snowy_golem_house_zombie`     | `minecraft:village_snowy`       |
| `growsseth:village/savanna/savanna_golem_house`        | `minecraft:village_savanna`     |
| `growsseth:village/savanna/savanna_golem_house_zombie` | `minecraft:village_savanna`     |

The house variants are available in [Gamemaster mode](https://github.com/filloax/ruins-of-growsseth/wiki/EN-%E2%80%90-Gamemaster-Mode) as standalone structures that can be manually placed.
</details>

<br><br>



## The Ruined Tower

![enchant_tower](https://github.com/filloax/ruins-of-growsseth/assets/86307814/dfa335e9-b664-4030-aa23-4295bc7e1725)

The logo of the mod. This structure has a strong connection to the game's lore, is very rare, and can be found in mountains.

It teaches the player how to use the enchanting table through diary narration and environmental clues. Along the ascent, there are various carved bookshelves containing enchanted books. At the top, there are the materials needed to craft an enchanting table, and a space to place it to see the available enchantment level changes.

Created by Reivaxelain.

<details>
<summary>Biomes</summary>

```json
"#c:is_mountain/peak"
```
</details>

<details>
<summary>Loot</summary>
Chests along the ascent (there are 2): 1 book with random enchantments between levels 20 and 30, 0-2 experience bottles, 1-5 books, 6-15 lapis lazuli.

Chest at the top: 2 diamonds (so you can craft the table with obsidian), 1 iron sword with 50 durability and random enchantments between level 30 and 40, 1-5 books, 6-15 lapis lazuli, chance for the disc "Missiva nell'Ombra" or a fragment for the disc "Ballata del Respawn".
</details>

<br><br>



## The Abandoned Forge

![forge](https://github.com/filloax/ruins-of-growsseth/assets/86307814/a580cdfc-6249-4e10-bd4b-a5a40a590445)

Originally cut content, now an integral part of the mod.

It shows the player the existence of all the blocks related to forging and enhancing weapons and armor: anvil, grindstone, smithing table, and blast furnace.
It contains a Wither painting (as foreshadowing/clue on how to create it) and a broken portal to indicate the connection with the Nether.

Created by Reivaxelain.

<details>
<summary>Biomes</summary>

```json
"#c:is_hill",
"#c:is_forest",
"#c:is_jungle",
"#c:is_plains",
"#c:is_savanna",
"minecraft:meadow"
```
</details>

<details>
<summary>Loot</summary>
1 Growsseth forging schematic (for the smithing table), 2 books with random enchantments between levels 10 and 20 (for the anvil or grindstone), 1-3 iron swords, 10-20 iron ingots, chance for the disc "Abbandonati" or a fragment for the disc "Ballata del Respawn".
</details>

<details>
<summary>Spoiler</summary>
The painting hides a secret...
</details>

<br><br>



## The Beekeeper's House

![beekeeper_house](https://github.com/filloax/ruins-of-growsseth/assets/86307814/3e1e09cc-7ea3-4e07-8389-c84de148c8c8)

A ruined cottage that can be found in flowered forests and meadows. The homeowner, now a zombie, continues steadfastly to take care of her bees (cannot burn like normal zombies, has a hidden stone button under the hat).

This structure exists to teach everything about beekeeping in the game and the things connected to it (candles, campfires, etc.).

House entirely created by Vovalcool, then tweaked into ruins by Reivaxelain.

<details>
<summary>Biomes</summary>

```json
"#c:is_flower_forest",
"minecraft:meadow"
```
</details>

<details>
<summary>Loot</summary>
Chest: 1 flint and steel, 1 shears, 1-3 empty bottles, 4-8 glass blocks, 1-2 candles, 4-8 strings, chance for the "Odi et Amo" disc or a fragment for the disc "Ballata del Respawn".

Barrels (there are 4): 14-20 honeycombs, 1-3 bottles of honey.
</details>

<br><br>



## The Musical Laboratory

![noteblock_lab](https://github.com/filloax/ruins-of-growsseth/assets/86307814/02d35b91-cf39-499a-a935-4b44abdce963)

A structure that teaches the player how to use noteblocks, presenting a calibrated circuit that plays the main theme of Outer Wilds, and contains in the diary subtle foreshadowing on the uses of amethyst (sculk sensors and allay duplication).

Created by bb01.

<details>
<summary>Biomes</summary>

```json
"#c:is_taiga"
```
</details>

<details>
<summary>Loot</summary>
Upstairs chests: 3-6 rotten flesh, 2-4 poisonous potatoes, 3-6 cobwebs, 1-3 among the discs variations of "Giorgio", "Binobinooo", and "Ancora Qui", and chance for a fragment for the disc "Ballata del Respawn".

Basement chests: 1-2 repeaters, 2-4 redstone torches, 5-7 redstone dusts, 3-5 sticks, 1-3 red wool, 1-3 white wool, 1-3 strings, 5-8 amethyst shards.
</details>

<br><br>



## The Conduit Church

![conduit_church](https://github.com/filloax/ruins-of-growsseth/assets/86307814/93db86c0-72b6-4098-b989-48c848c43afb)

Together with the tower, it is a main structure of the mod's story, being linked to the rites of the sea. It is also rarer than the other mod structures (but slightly less than the tower).

It presents a construction to be repaired in which to insert the conduit. Finding the secret passage to an underwater labyrinth with writings on the walls (a reminiscence of one pair of videogames) presents a riddle on how to rebuild the structure and craft the Conduit.

Created by Reivaxelain.

### Translation:

<details>
<summary>Biomes</summary>

```json
"#c:is_deep_ocean"
```
</details>

<details>
<summary>Loot</summary>
Chests above the seabed (there are 3): 1-2 nautilus shells, 3-6 prismarine bricks, 3-6 prismarine blocks, 5-10 prismarine shards, 5-10 prismarine crystals, 5-10 gold ingots, 5-10 cod, 5-10 bones.

In the suspicious gravel: a 50% chance to find the mod sherds; otherwise, gravel loot consists of various vanilla sherds, an iron axe, and the following: emerald, cod, coal, gold nugget.

Hidden treasure: 1 heart of the sea, 1 trident with 50 durability, curse of vanishing, and enchantments from level 25-35, from 1-2 enchanted golden apples, 3-5 diamonds, 10-20 gold ingots (5-10 with two rolls to fill the chest more), 5-10 prismarine shards, 5-10 prismarine crystals, chance for one of the discs between "Caco Caco" and "Pesci Strani" or a fragment for the disc "Ballata del Respawn".
</details>

<br><br>

## The Musical Ship

![noteblock_ship](https://github.com/filloax/ruins-of-growsseth/assets/86307814/619091be-4923-47e9-9cee-6fa9fb4334dd)

A version of the musical laboratory that was not selected for the Cydonia version, and that was used in the Community version of the mod.

In the hold, there is the same circuit as the laboratory in a more compact version. The captain's room features his diary and a record player.

Being considered an extra structure, it is not part of the researcher's quest.

Created by Reivaxelain.

<details>
<summary>Biomes</summary>

```json
"#c:is_hill",
"#c:is_forest",
"#c:is_jungle",
"#c:is_plains",
"#c:is_savanna",
"minecraft:meadow"
```
</details>

<details>
<summary>Loot</summary>
Chest: 2-3 mod music discs, 10-20 redstone dust, 1-2 empty maps, 1 compass, 1-3 among the variations of "Giorgio", "Binobinooo", and "Ancora Qui" discs, and chance for a fragment for the disc "Ballata del Respawn".

Barrels: 0-10 among water bottles, sandwiches, cooked steaks, and cooked porkchops (only one type of item per barrel).
</details>

<br><br>

## The Conduit Ruins

![conduit_ruins](https://github.com/filloax/ruins-of-growsseth/assets/86307814/e956380a-21f4-4c9b-b975-2e2c2f49d659)

Original version of the conduit ruins, later replaced by the church in the Cydonia version.

It is a sort of underwater square whose purpose is unknown, but where offerings to some deity were probably made. At the top of the central structure, there is a destroyed building to be repaired, to put the Conduit inside.

Being considered an extra structure, it is not part of the researcher's quest.

Created by bb01.

<details>
<summary>Biomes</summary>

```json
"#c:is_deep_ocean"
```
</details>

<details>
<summary>Loot</summary>
Chests: 1-2 nautilus shells (to foreshadow the conduit), 0-1 fishing rods with random enchantments, 3-4 prismarine blocks (to rebuild the structure), 3-6 prismarine shards, 2-4 sea lanterns, 3-6 prismarine crystals, 1-4 salmon, 1-3 dried kelp blocks, chance for one of the discs between "Caco Caco" and "Pesci Strani" or a fragment for the disc "Ballata del Respawn".

In the suspicious gravel: 50% chance to find the mod fragments, or otherwise vanilla sherds, iron axe, emerald, cod, coal, gold nugget.
</details>
