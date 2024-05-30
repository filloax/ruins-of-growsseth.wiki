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

The Researcher is the only Entity added by the mod and serves as the central reference point for obtaining maps for its various structures and other items from the mod. It has the ability to engage in dialogue.

Numerous interactions are possible, explained below.

The Researcher can be found in the [researcher's tent](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Strutture#la-tenda-del-ricercatore), along with their faithful donkey.

By default (based on the [**singleResearcher**](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Configurazione) setting), all Researchers in the game world share the same memory, representing the idea of the same character moving around.

## Trades

Like regular Villagers, the Researcher offers items for emeralds upon interaction. Their trades are different for each player and depend on various mod [settings](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Configurazione).

The trade mode also impacts the progress of the Researcher's quest and, by extension, the mod. The modes are as follows:

| :-- |

This functionality can be modified via [datapack](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Datapack).

## Behavior

During the day, the Researcher wanders around up to 15 blocks away from their spawn point. At night, they return inside the tent.

### Dialogues

The main feature of the Researcher is their ability to respond to many triggers with dialogues.

<details>
<summary>Dialogues</summary>


This functionality can be modified via [datapack](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Datapack).

</details>

### Journal

The Researcher will have more to say about discovered structures.

<details>
<summary>Journal</summary>

Each time a player returns to a Researcher after discovering a new structure, the Researcher will leave a book with text about it on their lectern. 

*Currently, this only works in single Researcher mode.*

This functionality can be modified via [datapack](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Datapack).

</details>

### Combat

The Researcher is not just a defenseless merchant.

<details>
<summary>Combat</summary>

They have an "annoyance" counter for each player that ranges from 0 (initial state) to 3, which increments by 1 with each hit taken and decreases every 10 seconds if not hostile.
When the counter reaches 3, they become hostile toward the provoking player and cease being hostile once the player leaves and the counter drops to 2.
If the player is in creative mode, the world difficulty is peaceful, or the immortal researcher option is active, this system does not work, and the dialogues change when hit.

The Researcher is hostile, in order, to:

-   Players who have angered them
-   The mob that last attacked them *(if the setting allowing them to interact with mobs is active)*
-   Mobs of certain categories *(Zombies, skeletons, and all types of raiders + vex)* that are targeting them
-   Mobs from the above categories EVEN IF not targeting them, if they are within 10 blocks of them *(if a specific setting is active)*

When aggressive, they refuse trades or name tags and have limited dialogues.

If aggressive and hit by an arrow within a 90-degree cone in front of them, they block it.

</details>

### Effects

<details>
<summary>Effects</summary>

They possess the following unique effects:

-   Serenity: active when not aggressive, takes 1 damage point from any source *(except void, /kill command, and players in creative mode)*;
-   Fighting Spirit: active when aggressive, receives 35% less damage from any source *(to balance magical damage, applied before any other calculation and bypassed by void damage and the /kill command)*;
-   Justice: when fighting mobs or being cheesed, regenerates one heart per second *(various levels function like regeneration)*.

</details>

### Anti-Cheese

<details>
<summary>Anti-Cheese</summary>

There are two anti-exploit/cheat systems configurable from the settings:

-   Checks how much time has passed since they were last near the tent, and if more than 5 minutes have passed, they use an ender pearl to return home; if the option is active, they cannot enter Nether or End portals.
-   While aggressive, checks if they are blocked or trapped, and if so, they drink a Turtle Master potion and activate passive regen to avoid being cheesed.

They have a counter that increments under the following conditions: they have not moved at least 4 blocks from the last recorded position, have been hit in the last 2 seconds, have not attacked for at least 5 seconds. When any condition is no longer valid, it resets the recorded position and the counter.

</details>

## Items

In their right hand, they hold their special **Researcher’s Dagger** with Mending and Unbreaking III, which has 5 attack points.

If in trouble, they use the following items while retreating, in order of priority:

-   **Ender pearl** to return to the tent, under the conditions mentioned above
-   **Jump Boost II potion**, when the enemy is at least two blocks higher than them and within 4 blocks
-   **Turtle Master II potion**, when blocked for more than two seconds during combat (see details above)
-   **Water Breathing potion**, when taking drowning damage
-   **Fire Resistance potion**, when taking fire or lava damage
-   **Regeneration II potion**, when not at full health
-   **Honey bottle**, when taking poison damage

## Drops

<details>
<summary>Drops</summary>

If killed, drops 25 experience points (5 more than a ravager, half of a Wither) and the undamaged dagger with the added enchantment of Bane of Arthropods V*.
If the single Researcher option is active, once killed, they disappear from the world permanently (or until the command [`/greset`](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Comandi-mod#greset) is used).

*\*Why don’t they have it while possessing it? They used to beat 3 withers alone, that’s why.*

</details>

## Attributes and Parameters

<details>
<summary>Attributes and Parameters</summary>

-   40 maximum health points (20 hearts)
-   10 armor points and 0 toughness points
-   0.6 movement speed when wandering and returning to the tent (normal villagers have 0.5)
-   0.7 movement speed when aggressive, which increases by 30% for 3 seconds each time they take damage
-   20 blocks of follow range (beyond which they stop chasing hostile mobs)
-   13 base attack points (plus the dagger's damage)
-   0.7 blocks of initial attack range (for reference: other mobs have 0.828)

</details>