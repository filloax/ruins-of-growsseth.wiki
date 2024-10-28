### Researcher

<div style="float: right; width: 200px; max-width: 25%">

<table>
<thead>
    <tr>
    <td colspan="2">
    <b>Researcher</b>
    </td>
    </tr>
</thead>
<tbody>
    <tr>
    <td colspan="2">
    <img src="https://github.com/filloax/ruins-of-growsseth/assets/3884952/f48013d6-f969-48d5-8d70-cc3436171a40" alt="Researcher talking"/>
    </td>
    </tr>
    <tr>
        <td>
        Health Points
        </td>
        <td>
        40 (♥♥♥♥♥♥♥♥♥♥)
        </td>
    </tr>
</tbody>
</table>

</div>

The Researcher is the only Entity added by the mod and serves as the central point for obtaining maps for its various structures and other mod items, and it has the ability to engage in dialogue.

Numerous interactions are possible, which are explained below.

It can be found in the [researcher’s tent](https://github.com/filloax/ruins-of-growsseth/wiki/EN-%E2%80%90-Structures#researchers-tent), along with its faithful donkey.

By default (based on the [**singleResearcher**](https://github.com/filloax/ruins-of-growsseth/wiki/EN-%E2%80%90-Config) setting), all Researchers in the game world share the same memory for dialogues and other progress, with the idea that they represent the same character moving around.

## Trades

Like normal Villagers, the Researcher offers items for emeralds if interacted with. His trades are different for each player and depend on various [mod settings](https://github.com/filloax/ruins-of-growsseth/wiki/EN-%E2%80%90-Config).

The trading mode also affects the progress of the researcher's quest and, by extension, the mod. The modes are as follows:

| Mode                      | Quest | Description                                                                                                                                                                                                  |
| :------------------------ | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Progress** *(default)*  | ✔️    | The researcher sells one map at a time, and new maps are unlocked for each new structure found. A random selection of extra items is sold based on discovered structures.                                    |
| **Random**                | ❌    | The researcher sells a fixed (configurable) number of maps for randomly chosen structures, plus a fixed (configurable) number of random extra items. Each instance of the researcher sells different items.  |
| **Progress (Growsseth)**  | ✔️    | Like Progress, but with a fixed order similar to the series by Cydonia. Activated only in Growsseth world mode.                                                                                                  |
| **Gamemaster**            | ✔️    | Trades and the quest are controlled by the Gamemaster.                                                                                                                                                        |

The mentioned quest is the story of the mod and will activate as the player discovers structures. For more info, go to the [spoiler page](https://github.com/filloax/ruins-of-growsseth/wiki/EN-%E2%80%90-Researcher-(spoilers)).

How the configuration impacts the modes is as follows, in order of priority:

- `webDataSync` (web config) and `webTrades` active: _Gamemaster_
- Growsseth world: _Progress (Growsseth)_
- `singleResearcher` and `singleResearcherProgressTrades` active: _Progress_
- Otherwise: _Random_

If a player "borrows" his donkey, prices will increase until it is returned. If his work tools (lectern and table) are damaged, he will refuse to trade until they are rebuilt.

Available trades can be modified via [datapack](https://github.com/filloax/ruins-of-growsseth/wiki/EN-%E2%80%90-Datapack).

## Behavior

During the day, he roams up to 15 blocks away from the spawn point. At night, he returns to the tent. His leather boots allow him to climb powder snow and walk on it, and his menacing look keeps creepers away from the tent.

### Dialogues

The main feature of the researcher is his ability to respond to many triggers with dialogues.

<details>
<summary>Dialogues</summary>

The researcher has numerous dialogues for various situations, called *events*. For a complete list of events, you can go to the [datapack page](https://github.com/filloax/ruins-of-growsseth/wiki/EN-%E2%80%90-Datapack).

The researcher will greet a player upon arrival and departure, differently depending on the time and the time since the last encounter. He might find it annoying if approached too often. He will also react to fights, death, and some interactions with the donkey. Obviously, progress in the story will also be indicated by special dialogues.

Several dialogues are unique and non-repeatable (generally the long ones, like the first greeting). Longer dialogues are split into multiple chat messages, each giving the player the time to read it before passing to the next one (reading time is configurable). Interacting with the researcher when there are queued messages skips the current one.

If a nametag is used on him, the name displayed in dialogues will be changed, and he will react. He will have special comments for some "special" names...

<details>
<summary>Special names</summary>

(Not case sensitive)

- Ricercatore
- Franco
- Folgo
- Foldo
- Palle
- Sabaku
- Lucio
- Lionel
- Julius
- Nicolaos
- Wazo
- Efisio
- Ruslan
- Grumm
- Dinnerbone
- Jeb_
- Toast
- Johnny
- Manfredo
- Synergo

</details>

Dialogue logic and text can be modified via [datapack](https://github.com/filloax/ruins-of-growsseth/wiki/EN-%E2%80%90-Datapack).

</details>

### Journal

The researcher will have more to say about discovered structures.

<details>
<summary>Journal</summary>

Each time a player returns to a Researcher after discovering a new structure, the Researcher will leave a book about it on his lectern.

*Currently only works in single Researcher mode.*

This functionality can be modified via [datapack](https://github.com/filloax/ruins-of-growsseth/wiki/EN-%E2%80%90-Datapack).

</details>

### Combat

The Researcher is not just a defenseless trader.

<details>
<summary>Combat</summary>

He has an "annoyance" counter for each player that ranges from 0 (initial state) to 3, which is incremented by 1 for each hit received and decreases every 10 seconds if he is not hostile.
When the counter reaches 3, he becomes hostile towards the player who provoked him and stops being hostile once the player distances himself and the counter drops to 2.
If the player is in creative mode, the world difficulty is peaceful, or the immortal researcher option is active, this system does not work, and the dialogues change when hit.

He is hostile, in order, to:

- Players who made him angry
- The last mob that attacked him *(if the config setting allowing interaction with mobs is active)*
- Mobs of certain categories *(Zombies, skeletons, and all types of raiders + vex)* targeting him
- Mobs of the above categories EVEN IF they are not targeting him within 10 blocks of him *(configurable)*

When aggressive, he will refuse trades or name tags and will have limited dialogues.

If aggressive and hit by an arrow within a 90° cone in front of him, he will parry it.

</details>

### Effects

<details>
<summary>Effects</summary>

He has the following unique effects:

- Serenity: active when not aggressive, takes 1 point of damage from any source *(except void, /kill command, and players in creative mode)*;
- Fighting Spirit: active when aggressive, takes 35% less damage from any source *(to balance magical damage, applied before any other calculation and bypassed by void damage and /kill command)*;
- Justice: when fighting mobs or being cheesed, he regenerates one heart per second *(various levels exist similar to regeneration)*.

</details>

### Anti-cheese

<details>
<summary>Anti-cheese</summary>

There are two anti-exploit/cheat systems configurable from the settings:

- Checks how long it has been since he was near the tent, and if more than 5 minutes have passed, he uses an ender pearl to return home; if the option is active, he cannot enter Nether or End portals. The same option also makes him teleport back to the tent 3 seconds after being stuck in a wall.
- While aggressive, he checks if he is stuck or trapped, and if he is, he drinks a Turtle Master potion and activates passive regen to avoid being cheesed. The same option also prevents him from going under 50% health when suffocating inside walls.
    - He has a counter that increments when the following conditions are met: has not moved at least 4 blocks from the last recorded position, has been hit in the last 2 seconds, has not attacked for at least 5 seconds. When one of the conditions no longer applies, it resets the recorded position and the counter.

</details>

## Items

In his right hand, he holds his special **Researcher's Dagger** with Mending and Unbreaking III, which has 5 attack points.

If in trouble, he uses the following items while slowing down, in order of priority:

- **Ender pearl** to return to the tent, when the conditions mentioned above apply
- **Jump Potion II**, when the enemy is at least two blocks higher than him and within 4 blocks
- **Turtle Master Potion II**, when blocked for more than two seconds during combat (see details above)
- **Water Breathing**, when taking drowning damage
- **Fire Resistance**, when taking fire or lava damage
- **Regeneration II**, when not at full HP
- **Honey Bottle**, when taking poison damage

## Drops

<details>
<summary>Drops</summary>

When killed, he drops 25 experience points (5 more than a ravager, half of a Wither) and drops the undamaged dagger with the added Smite V enchantment*.
If the single researcher option is active, once killed, he will disappear from the world forever (or at least until the [`/greset`](https://github.com/filloax/ruins-of-growsseth/wiki/EN-%E2%80%90-Mod-commands#greset) command is used).

*\*Why doesn't he have this enchantment when he is holding it? He could defeat 3 withers by himself, that's why.*

</details>

## Attributes and Parameters

<details>
<summary>Attributes and Parameters</summary>

- 40 maximum hit points (20 hearts)
- 10 armor points and 0 toughness points
- 0.6 movement speed when roaming and returning to the tent (normal villagers have 0.5)
- 0.7 movement speed when aggressive, which increases by 30% for 3 seconds each time he takes damage
- 20 blocks of follow range (beyond which he stops chasing hostile mobs)
- 13 base damage (plus the dagger's damage)
- 0.7 blocks of initial attack range (for reference: other mobs have 0.828)

</details>