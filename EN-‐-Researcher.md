Here's the translation of the Researcher's specifications:

Various parameters of the Researcher:

- During the day, it roams up to 15 blocks away from the spawn point; at night, the radius reduces to 3 blocks, and it returns to its tent.
- It has a movement speed of 0.6 when roaming and returning to the tent, and 0.7 when aggressive, increased by 30% for 3 seconds each time it takes damage.
- It has 40 maximum health points (20 hearts) and 10 armor points, with 0 toughness points.
- Its follow range is 20 blocks.
- It has a base attack of 13 points, to which 5 points are added with its dagger.
- It carries a dagger with Restoration and Unbreaking III Enchantments in its right hand.
- It has an initial attack range of 0.7 blocks (before the bounding box calculation added in 1.20.4), compared to the 0.828 blocks of other mobs, so it doesn't strike from too far away.

It has an "annoyance" counter for each player ranging from 0 (initial state) to 3, which increases by 1 for each hit received and decreases every 10 seconds if not hostile. When the counter reaches 3, it becomes hostile towards the player who provoked it, and it stops being hostile once the player evades it and the counter decreases to 2. If the player is in creative mode, the world difficulty is peaceful, or the immortal researcher option is active, this system doesn't work, and the dialogues change when hit.

There are two anti-exploit/cheat systems configurable from the settings:

- It checks how much time has passed since it was last near the tent, and if more than 5 minutes have passed, it uses an ender pearl to return home; if this option is active, it cannot enter Nether or End portals.
- While aggressive, it checks if it's stuck or trapped, and if so, it drinks a Turtle Master potion and activates passive regeneration to prevent being exploited.

When in difficulty, it uses the following items while slowing down by 0.1 movement unit, in order of priority:

- Ender pearl to return to the tent, under the specified conditions.
- Jump II potion when the enemy is at least two blocks higher and within 4 blocks.
- Turtle Master II potion when blocked for more than two seconds during combat.
- Water Breathing potion when taking drowning damage.
- Fire Resistance potion when taking fire or lava damage.
- Regeneration II potion when not at full health.
- Honey Bottle when poisoned.

It's hostile, in order, to:

- Players who have angered it.
- The mob that last attacked it (if the setting allowing it to interact with mobs is active).
- Mobs of certain categories (Zombies, Skeletons, all types of raiders, and Vexes) that are targeting it.
- Mobs from the above categories EVEN IF not targeting it and are within 10 blocks (if a specific setting is active).

When aggressive, it refuses to trade or take nametags and does not engage in any dialogues except the following:

- Dialogues when hit by a player with whom it's not yet angry.
- Dialogue for anti-cheat activation.
- Dialogue when its health drops below a third.
- Death dialogue.

It possesses the following unique effects (otherwise obtainable only through commands):

- Serenity: active when not aggressive, takes 1 point of damage from any source (except void, /kill command, and players in creative mode).
- Fighting Spirit: active when aggressive, receives 35% less damage from any source (applied before any other calculation and bypassed by void damage and the /kill command, to balance magical damage).
- Justice: when fighting mobs or being exploited, regenerates one heart per second (with different levels that function as regeneration).

If aggressive and hit by an arrow within a 90-degree cone in front of it, it blocks.

<details>
<summary>Spoiler in case it is defeated:</summary>

If killed, it drops 25 experience points (5 more than a ravager, half of a Wither) and the undamaged dagger to which the Curse of Doom V enchantment is added (it doesn't have it by default because otherwise, it could defeat three Withers alone, but according to lore, it should have it).
If the single researcher option is active, once killed, it will disappear from the world forever (or at least until the /greset command is used, and a new one is spawned).
</details>
