# Introduction
Each of the gods can be fully customized! Users can tweak each deity and the manner in which players earn favor by using a datapack. This is done by providing a datapack with customized JSON files for each deity. The JSON file must specify:

## Deity name
`name` ("modid:deityname"): the namespaced id of the deity. Must be unique. Used for translation, texture, and altar block
 * Example: `"name": "greekfantasy:zeus"`

## Gender
`female` (true/false): true if the statue model is female
 * Example: `"female": false`

## Left hand item
`left_hand` (item stack): the item held in the left hand of the altar block. Optional (defaults to empty item stack).
 * `id` ("modid:itemname"): the namespaced id of the item
 * `Count` (number): the item stack size, usually 1
 * Example: `"left_hand": { "id": "minecraft:air", "Count": 0 }`

## Right hand item
`right_hand` (item stack): the item held in the right hand of the altar block. Optional (defaults to empty item stack).
 * `id` ("modid:itemname"): the namespaced id of the item
 * `Count` (number): the item stack size, usually 1
 * Example: `"right_hand": { "id": "greekfantasy:thunderbolt", "Count": 1 }`

## Favor effects
`effects` (array): the random effects this deity can give players
 * Each effect has the following tags:
   * `minlevel` (number): the minimum favor level of the player for the effect to be chosen
   * `maxlevel` (number): the maximum favor level of the player for the effect to be chosen
   * `mincooldown` (number): the minimum number of ticks to wait after choosing this effect before choosing another effect
 * Depending on the effect, you must specify _one_ of the following tags:
   * `potion` (potion effect instance): a potion effect to give to the player
     * `Id` (number): the byte id of the potion effect
     * `Amplifier` (number): the potion effect level
     * `Duration` (number): the length of the potion effect in ticks
     * Example: `"potion": { "Id": 10, "Amplifier": 0, "Duration": 200 }, "minlevel": 1, "maxlevel": 4, "mincooldown": 3500`
   * `item` (item stack): an item to give to the player
     * `id` ("modid:itemname"): the namespaced id of the item
     * `Count` (number): the size of the item stack
     * Example: `"item": { "id": "minecraft:emerald", "Count": 2 }, "minlevel": 6, "maxlevel": 10, "mincooldown": 5000 }`
   * `summon` (NBT tag): a mob to summon in the area around the player (within 8 blocks)
     * `id` ("modid:entityname"): the namespaced id of the mob
     * Any other NBT tags
     * Example: `"summon": { "id": "minecraft:creeper", "powered": true, "CustomName": "Wrath of Zeus" }, "minlevel": -6, "maxlevel": -10, "mincooldown": 8000 }`
   * `function` ("modid:functionname"): the namespaced location of a `.mcfunction` file to run. Located at `data/modid/functions/favor_effect/functionname.mcfunction`
     * Example: `"function": "greekfantasy:set_storming", "minlevel": -3, "maxlevel": -6, "mincooldown": 5000 }`

## Mob kill Favor values
`kill_favor_map` (map): a set of entity ids and the favor value of each one when killed
* Entries should have the format `"modid:entityname": number`
* Example: `"greekfantasy:elpis": -20`

## Item offering Favor values
`item_favor_map` (map): a set of item ids and the favor values of each one when given to an altar
* Entries should have the format `"modid:itemname": number`
* Example: `"minecraft:diamond": 20`

## Example deity JSON
Here is a full example of a valid deity json, this one located at `data\greekfantasy\deity\hades.json`
```
{
  "name": "greekfantasy:hades",
  "female": false,
  "left_hand": {
    "id": "minecraft:skeleton_skull",
    "Count": 1
  },
  "right_hand": {
    "id": "minecraft:air",
    "Count": 0
  },
  "effects": [
    {
      "potion": {
        "Id": 15,
        "Amplifier": 0,
        "Duration": 600
      },
      "minlevel": -1,
      "maxlevel": -10,
      "mincooldown": 4100
    },
    {
      "summon": {
        "id": "greekfantasy:orthus"
      },
      "minlevel": -4,
      "maxlevel": -10,
      "mincooldown": 4600
    },
    {
      "item": {
        "id": "minecraft:blaze_rod",
        "Count": 1
      },
      "minlevel": 2,
      "maxlevel": 4,
      "mincooldown": 2400
    }
  ],
  "kill_favor_map": {
    "minecraft:blaze": 3,
    "minecraft:zombified_piglin": 4,
    "minecraft:zombified_hoglin": 6,
    "greekfantasy:cerberus": -35
  },
  "item_favor_map": {
    "minecraft:bone": 2,
    "minecraft:glowstone_dust": -4,
    "greekfantasy:cerberus_head": -10,
    "greekfantasy:helm_of_darkness": 28
  }
}
```
Please note that dynamically created deities are not currently supported. Users can only customize the existing deity files.