Here is an explanation on how to set up the JSON data format for the mod that is sent via the [Gamemaster Mode](https://github.com/filloax/ruins-of-growsseth/wiki/EN-%E2%80%90-Gamemaster-Mode).

When web synchronization is active and configured, the mod requests a JSON file from the set endpoint every so often (or manually with the /reloadremote command) in the following format (updated to version 2 of the API).

**Note: The web app "Egobalego at Home" automatically generates the JSON, this page is only useful if someone wants to create it manually to upload it to custom endpoints** (or by using the [`egobalego-no-gui`](https://github.com/filloax/ruins-of-growsseth/tree/dev/1.21.0/tools/egobalego-no-gui) script).

Note 2: when the JSON refers to the "documentation", it is referring to the [guides](https://github.com/costantin0/egobalego-at-home/tree/main/program/templates/content/en_us) from Egobalego at Home.

```jsonc
[

    /* Base Template (these parameters are mandatory regardless of the type): */
    {
        "id": "0",              // Identifier for the event, prevents repeating the same event
        "type": "",             // Type of event (structure, final quest step, etc.)
        "active": false         // Whether the event is active or not
    },

    /* Structure Template: */
    {
        "id": "1",
        "type": "structure",

        /* Which structure to spawn, the structure IDs in the mod are (namespace "growsseth"):
           "researcher_tent", "marker", "cave_camp", "golem_variants/(zombie_)BIOME_golem_house", "enchant_tower",
           "noteblock_lab", "beekeeper_house", "conduit_church", "forge", "noteblock_ship", and "conduit_ruins" */
        "structure": "namespace:structure_id",

        /* Spawn coordinates (each structure has an offset to place
           its center at your feet, try in-game with /place to decide): */
        "x": 0,
        "y": 0,
        "z": 0,

        /* OPTIONAL: structure rotation, "none" keeps it as spawned with a structure block or /place,
           "clockwise_90", "counterclockwise_90" and "180" rotate it, if the line is not present, it is decided by the game */
        "rotation": "none",
        "active": false
    },

    /* Final Quest Step Template: */
    {
        "id": "2",
        "type": "questStep",

        /* Name of the step to activate, they are "researcher_end_quest_start", "researcher_end_quest_zombie"
           and "researcher_end_quest_leave" (requires curing the researcher): */
        "name": "",

        "active": false
    },

    /* Researcher Trade Template: */
    {
        // Predefined trades
        "id": "3",
        "type": "tradePreset",
        "name": "",             // The name of the predefined trade, found in the documentation (example: "sell_trim")
        "active": false
    },
    {
        // Custom trades
        "id": "4",
        "type": "tradeCustom",
        "content": "",          // The trade in JSON format (see the documentation)
        "active": false
    },

    /* Communication Templates: */
    {
        // Researcher's dialogue for the next time he is approached
        "id": "5",
        "type": "dialogue",
        "content": "",          // Dialogue content (use \n to split messages in chat, see documentation for more)
        "active": false
    },
    {
        // On-screen notification
        "id": "6",
        "type": "toast",
        "icon": "namespace:item_id",    // OPTIONAL: notification icon (notifications without an icon will have an exclamation mark as icon and a blue background)
        "title": "",                    // Notification title
        "content": "",                  // Notification body
        "active": false
    },
    {
        // Researcher diaries
        "id": "7",
        "type": "researcherDiary",
        "structure": "namespace:structure_id",  // OPTIONAL: The structure for which the diary is to be replaced (otherwise created as new)
        "title": "",            // Diary title, if ending with /endDiary replaces the end quest diary
        "content": "",          // Diary content (use "\n for line breaks and %PAGEBREAK% to change pages)
        "active": false
    },
    {
        // Structure books
        "id": "8",
        "type": "structureBook",
        "structure": "namespace:structure_id",      // The structure for which the book is to be replaced
        "content": "",          // Book content (see documentation for the format)
        "active": false
    },

    /* Special Operations Templates: */
    {
        // Actual game commands
        "id": "9",
        "type": "command",
        "content": "",          // Command without "/" at the start
        "active": false
    },
    {
        "id": "10",
        "type": "operation",

        /* Operation name, those in the mod are "rmResearcher",
           "tpResearcher", "rmTent" and "spawnResearcher": */
        "name": "",

        /* OPTIONAL: use only for events requiring coordinates */
        "x": 0,
        "y": 0,
        "z": 0,

        "active": false
    }
]
```
