The mod adds several commands, useful for debugging its functions or alternatives to vanilla commands with added compatibility for mod features.

### Gmaster

Todo


### Glocate

`/glocate structure <structure> [timeout] [notify=true]`

Similar to `/locate structure <structure>`, but allows setting a timeout in seconds after
which the search will be interrupted. Additionally, it runs in parallel with the server, without blocking it like
`/locate`. If `notify` is set, progress updates will be written in chat.

`/glocate jigsawStructure <structure> <jigsawId> [timeout] [notify=true]`

Same as above, but allows specifying an ID for a jigsaw piece to search for. For example, if looking for
a desert village containing a golem house, you would write:

`/glocate jigsawStructure minecraft:village_desert growsseth:village/desert/desert_golem_house`

### Gplace

`/gplace <structure> x y z [rotation=random] [usesY=true]`

Similar to `/place structure <structure> x y z`, but allows specifying additional parameters.
`rotation` indicates the structure's rotation, while `usesY` allows placing it exactly at the specified y coordinate.
Additionally, structures will be placed exactly at the specified x and y coordinates, instead of relying solely
on the chunk as with `/place`.

When used on non-mod structures, this command is equivalent to `/place`.

## Booktemplate

`/booktemplate @p bookId`

Provides the specified player with a book containing the specified [book template](./ITA---Datapack.md).

`/booktemplate list`

Lists all available book template IDs.

## Givestructmap

`/givestructmap @p minecraft:stronghold [minecraft:filled_map|growsseth:ruins_map]`

Gives the specified player a map pointing to the specified structure or structure tag. 
You can optionally specify which map item ID to use between the two in the example.

## Gdiary

`/gdiary title "Content page 1===Content page 2"`

If a Researcher is within 25 blocks, it makes them place a diary on the lectern containing the
specified content, with pages separated by '==='. Uses default content and title if not specified.

## Reloadremote

`/reloadremote`

If GM mode is active and connected to a Gamemaster, manually reloads data from the Gamemaster server.

## Greset

`/greset researcher|structures|all`

Resets mod data. If *researcher* is passed, it resets all permanent Researcher data 
(it's recommended not to have Researchers loaded to ensure success).
*structures* resets progress in discovering structures. *all* performs all the previous functions.


### Gquest [SPOILER]

<details>
<summary>Spoiler</summary>

`/gquest <ent @e|researcher> info`

Shows current data and progress of the Researcher's final quest. 

`researcher` uses the nearest Researcher as an abbreviation for '@e[type=growsseth:researcher,limit=1,sort=nearest]'.

`/gquest <ent @e|researcher> stage <stageId>`

Advances the quest to the specified stage, possibly skipping stages. Options are:

| Researcher quest stages |
| :---------------------- |
| start |
| zombie |
| healed |
| wait |
| home |
| ending |

</details>

`/gquest <ent @e|researcher> back`

Reverts the quest to the previous stage.