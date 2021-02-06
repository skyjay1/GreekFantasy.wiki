# Deity
Each of the gods can be fully customized! Users can tweak each deity and the manner in which players earn favor by using a datapack. This is done by providing a datapack with customized JSON files for each deity. The JSON file must specify:
 * [Deity name](#deity-name) (Required)
 * [Enabled](#enabled) (Required)
 * [Female](#female)
 * [Left Hand item](#left-hand-item)
 * [Right Hand item](#right-hand-item)
 * [Base](#base)
 * [Overlay](#overlay)
 * [Favor Effects](#favor-effects)
 * [Triggered Favor Effects](#triggered-favor-effects)
 * [Mob Kill Favor Values](#mob-kill-favor-values)
 * [Item Offering Favor Values](#item-offering-favor-values)

Jump to [Example Deity JSON](#example-deity-json)

## Deity name
`name` ("modid:deityname"): the namespaced id of the deity. Must be unique. Used for translation, texture, and altar block
 * Example: `"name": "greekfantasy:zeus"`

## Enabled
`enabled` (true/false): true if the deity is activated. When false, favor effects for the deity are ignored and it is removed from the Mirror GUI. Altar blocks for a disabled deity can still be crafted and placed, but they have no use.
 * Example: `"enabled": true`

## Female
`female` (true/false): true if the statue model is female
 * Defaults to `false`
 * Example: `"female": false`

## Left hand item
`left_hand` (item stack): the item held in the left hand of the altar block. Optional (defaults to empty item stack).
 * `id` ("modid:itemname"): the namespaced id of the item
 * `Count` (number): the item stack size, usually 1
 * Defaults to `"minecraft:air"`
 * Example:
```
"left_hand": { 
  "id": "greekfantasy:thunderbolt", 
  "Count": 1 
}
```

## Right hand item
`right_hand` (item stack): the item held in the right hand of the altar block. Optional (defaults to empty item stack).
 * `id` ("modid:itemname"): the namespaced id of the item
 * `Count` (number): the item stack size, usually 1
 * Defaults to `"minecraft:air"`
 * Example: 
```
"right_hand": { 
  "id": "minecraft:air", 
  "Count": 0 
}
```

## Base
`base` ("modid:itemname"): the namespaced id of the block used for the deity altar
 * Defaults to `"greekfantasy:polished_marble_slab"`
 * Example: `"base": "minecraft:quartz_slab"`

## Overlay
`overlay` ("string"): the stone texture to overlay on the statue block
 * The overlay value is used to locate a file at `greekfantasy/textures/entity/statue/[overlay].png`
  * Accepted values are `"limestone"`, `"marble"`, `"wood"` or `"none"` (`"none"` disables the stone texture overlay)
 * Defaults to `"marble"`
 * Example: `"overlay": "wood"`

## Favor effects
`effects` (array): the random effects this deity can give players
 * Each effect has the following tags:
   * `minlevel` (number): the minimum favor level of the player for the effect to be chosen
   * `maxlevel` (number): the maximum favor level of the player for the effect to be chosen
   * `mincooldown` (number): the minimum number of ticks to wait after choosing this effect before choosing another effect
 * Depending on the effect, you must specify _one_ of the following tags:
   * `potion` (potion effect instance): a potion effect to give to the player
     * ~~`Id` (number): the byte id of the potion effect~~ _Deprecated; use `Potion` instead_
     * `Potion` ("modid:potionname"): the potion effect
     * `Amplifier` (number): the potion effect level
     * `Duration` (number): the length of the potion effect in ticks
     * Example: 
```
{
  "potion": { 
    "Potion": "minecraft:speed", 
    "Amplifier": 0, 
    "Duration": 200 
  }, 
  "minlevel": 1, 
  "maxlevel": 4, 
  "mincooldown": 3500
}
```
   * `item` (item stack): an item to give to the player
     * `id` ("modid:itemname"): the namespaced id of the item
     * `Count` (number): the size of the item stack
     * Example: 
```
{
  "item": { 
    "id": "minecraft:emerald", 
    "Count": 2 
  }, 
  "minlevel": 6, 
  "maxlevel": 10, 
  "mincooldown": 5000 
}
```
   * `summon` (NBT tag): a mob to summon in the area around the player (within 8 blocks)
     * `id` ("modid:entityname"): the namespaced id of the mob
     * Any other NBT tags
     * Example: 
```
{
  "summon": { 
    "id": "minecraft:creeper", 
    "powered": true, 
    "CustomName": "\"Wrath of Zeus\"" 
  }, 
  "minlevel": -6, 
  "maxlevel": -10, 
  "mincooldown": 8000 }
}
```
   * `function` ("modid:functionname"): the namespaced location of a `.mcfunction` file to run. Located at `data/modid/functions/favor_effect/functionname.mcfunction`
     * Example: 
```
{
  "function": "greekfantasy:set_storming", 
  "minlevel": -3, 
  "maxlevel": -6, 
  "mincooldown": 5000 }
}
```

## Triggered favor effects
`triggered_effects` (array): the triggered effects this deity can give players
* Each triggered effect has the following tags:
   * `trigger`: the effect trigger
     * `type` ("string"): the type of trigger. Values include:
       * `"break_block"`: triggered when the player breaks a block
       * `"effects_changed"`: triggered when a potion effect is added to a player
       * `"entity_hurt_player"`: triggered when an entity directly hurts the player
       * `"entity_killed_player"`: triggered when an entity kills the player
       * `"player_hurt_entity"`: triggered when a player hurts an entity
       * `"player_killed_entity"`: triggered when a player kills an entity
     * `data` ("modid:name"): the registry ID of whatever the trigger type expects. For instance, using the trigger type `"break_block"` requires that `data` is given a block id in the form of `"modid:block_name"`
   * `chance` (number): the base percent chance that this effect will be chosen when the trigger condition is met
   * `level_multiplier` (number): the additional percent chance per level. The final chance will be `chance+(level*level_multiplier)`
   * `effect`: the effect to give the player (see [Favor Effects](#favor-effects))
Example: 
```
"triggered_effects": [
  {
    "trigger": {
      "type": "break_block",
      "data": "minecraft:iron_ore"
    },
    "chance": 0.25,
    "level_multiplier": 0.05,
    "effect": {
      "item": { 
        "id": "minecraft:iron_ingot",
        "Count": 1
      },
      "minlevel": 5,
      "maxlevel": 10,
      "mincooldown": 70
    }
  }
]
```

## Mob kill Favor values
`kill_favor_map` (map): a set of entity ids and the favor value of each one when killed
* Entries should have the format `"modid:entityname": number`
* Example: `"greekfantasy:elpis": -20`

## Item offering Favor values
`item_favor_map` (map): a set of item ids and the favor values of each one when given to an altar
* Entries should have the format `"modid:itemname": number`
* Example: `"minecraft:diamond": 20`

## Example deity JSON
Here is a full example of a valid deity json, this one located at `data/greekfantasy/deity/hades.json`
```
{
  "name": "greekfantasy:hades",
  "female": false,
  "enabled": true,
  "left_hand": {
    "id": "minecraft:skeleton_skull",
    "Count": 1
  },
  "right_hand": {
    "id": "minecraft:air",
    "Count": 0
  },
  "base": "minecraft:polished_blackstone_slab",
  "overlay": "none",
  "effects": [
    {
      "potion": {
        "Potion": "minecraft:blindness",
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
  "triggered_effects": [
    {
      "trigger": {
        "type": "player_killed_entity",
        "data": "minecraft:wither_skeleton"
      },
      "chance": 0.35,
      "level_multiplier": 0.04,
      "effect": {
        "potion": {
          "Potion": "minecraft:regeneration",
          "Amplifier": 0,
          "Duration": 900
        },
        "minlevel": 1,
        "maxlevel": 10,
        "mincooldown": 60
      }
    },
    {
      "trigger": {
        "type": "entity_hurt_player",
        "data": "greekfantasy:zombie"
      },
      "chance": 0.15,
      "level_multiplier": 0.05,
      "effect": {
        "item": { 
          "id": "minecraft:rotten_flesh",
          "Count": 3
        },
        "minlevel": 5,
        "maxlevel": 10,
        "mincooldown": 74
      }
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
Please note that dynamically created deities are not currently supported. Users can only customize the existing deity files:
 * `aphrodite.json`
 * `apollo.json`
 * `ares.json`
 * `artemis.json`
 * `athena.json`
 * `demeter.json`
 * `dionysus.json`
 * `hades.json`
 * `hecate.json`
 * `hephaestus.json`
 * `hera.json`
 * `hermes.json`
 * `hestia.json`
 * `persephone.json`
 * `poseidon.json`
 * `zeus.json`

# Favor
Most of the favor settings are specified in the individual deity JSON files. Some settings can be tweaked in other ways.

## Config
The config file (`greekfantasy-common.toml`) determines the following:
* Whether favor depletes (tends toward zero) over time
* How quickly favor depletes 

## Favor Configuration Map
The entity favor configuration map is located at `data/greekfantasy/favor_configuration/favor_configuration.json`. This file allows datapacks to change which mobs are hostile/neutral or run away depending on a player's favor level. The format is as follows:

### Entity Favor Configuration
`entity_favor_configuration`: a list of mobs and some information about how they use favor levels
* `"modid:entityname"`: the name of the mob. Only living entities are allowed here.
  * `hostile`: (optional) the favor range that determines when the entity is hostile towards the player
    * `deity` ("modid:deityname"): the namespaced id of the deity
    * `minlevel` (number): the lowest level of favor that will cause the mob to be hostile
    * `maxlevel` (number): the highest level of favor that will cause the mob to be hostile
  * `flee`: (optional) the favor range that determines when the entity runs away from the player
    * `deity` ("modid:deityname"): the namespaced id of the deity
    * `minlevel` (number): the lowest level of favor that will cause the mob to run away
    * `maxlevel` (number): the highest level of favor that will cause the mob to run away
* Notes:
  * If a mob is normally hostile, including it in this list will cause it to be neutral when the player has a favor level outside of the given bounds
  * If a mob is normally neutral, including it in this list will cause it to be hostile when the player has a favor level inside the given bounds
  * If a mob is normally passive, including it in this list will do nothing.
  * The deity in the "hostile" tag does not need to match the deity in the "flee" tag
  * The "flee" attribute does not work reliably for flying creatures
  * `minlevel` can be greater than, less than, or equal to `maxlevel` and the correct level range will be inferred
* Example:
```
"entity_favor_configuration": {
  "minecraft:silverfish": {
    "hostile": {
      "deity": "greekfantasy:hades",
      "minlevel": -10,
      "maxlevel": 6
    },
    "flee": {
      "deity": "greekfantasy:hades",
      "minlevel": 7,
      "maxlevel": 10
    }
  }
}
```
The above example causes silverfish to _only_ be hostile when the player has a favor level with Hades of -10 to 6 (inclusive). When the player has a favor level with Hades of 7 or higher, silverfish will be neutral until attacked. Finally, silverfish will run away from players who have a favor level with Hades of 7 or higher.

### Enchantment Favor Configuration
`enchantment_favor_configuration`: a list of mobs and some information about how they use favor levels
* `"modid:enchantmentname"`: the name of the enchantment. Only some enchantments can configured.
  * Accepted values: `"lord_of_the_sea_enchantment"`, `"flying_enchantment"`, `"fireflash_enchantment"`, `"daybreak_enchantment"`
  * The enchantment name is followed by a favor range:
    * `deity` ("modid:deityname"): the namespaced id of the deity
    * `minlevel` (number): the lowest level of favor that will cause the mob to be hostile
    * `maxlevel` (number): the highest level of favor that will cause the mob to be hostile
  * Example: 
```
"enchantment_favor_configuration": {
  "flying_enchantment": { 
    "deity": "greekfantasy:hermes",
    "minlevel": 10,
    "maxlevel": 10
  }
}
```

### Special Favor Effect List
`special_favor_effects`: a list of special favor effects. These are more powerful but less customizable abilities that each god or goddess can perform.

Each entry has the following:
* `favor_range`: the favor range that determines when the effect can apply
  * `deity` ("modid:deityname"): the namespaced id of the deity
  * `minlevel` (number): the lowest level of favor that will cause the effect
  * `maxlevel` (number): the highest level of favor that will cause the effect
* `chance` (number): the percent chance for the effect to trigger [0.0-1.0]
* `level_multiplier` (number): the additional percent chance per level for the effect to trigger [0.0-1.0]
* `mincooldown` (number): the number of ticks to wait before applying another effect
* `multiplier` (number): (optional) used by some effect types, as shown below
* `potion` (potion effect instance): (optional) used by some effect types, as shown below
   * `Potion` ("modid:potionname"): the potion effect
   * `Amplifier` (number): the potion effect level
   * `Duration` (number): the length of the potion effect in ticks
* `type` ("string"): the special effect type. Acceptable values are:
  * `"arrow_damage_multiplier"`: adds or removes damage from arrows shot by a player _(Requires `multiplier` tag)_
  * `"breeding_offspring_multiplier"`: adds or removes offspring when the player breeds animals _(Requires `multiplier` tag)_
  * `"combat_start_effect"`: adds a potion effect when the player begins fighting _(Requires `potion` tag)_
  * `"crop_growth_multiplier"`: adds or removes growth stages of crops in a 6 block radius _(Requires `multiplier` tag)_
  * `"crop_harvest_multiplier"`: adds or removes drops when harvesting crops _(Requires `multiplier` tag)_
  * `"potion_bonus_length"`: adds (_does not remove_) time to potion effects _(Requires `multiplier` tag)_
  * `"potion_bonus_effect"`: adds a potion effect when the player drinks a potion _(Requires `potion` tag)_
  * `"mining_autosmelt"`: automatically smelts ores when mining
  * `"mining_cancel_ores"`: turns ores into cobblestone when mining
  * `"trading_cancel"`: prevents the player from trading with villagers
  * `"xp_multiplier"`: adds or removes experience when picking up XP orbs _(Requires `multiplier` tag)_

### Example Favor Configuration Map
Here is a full example of a valid favor configuration json. The file _must_ be located at `data/greekfantasy/favor_configuration/favor_configuration.json`
```
{
  "entity_favor_configuration": {
    "greekfantasy:centaur": {
      "hostile": {
        "deity": "greekfantasy:poseidon",
        "minlevel": -10,
        "maxlevel": -3
      }
    },
    "greekfantasy:gorgon": {
      "hostile": {
        "deity": "greekfantasy:poseidon",
        "minlevel": -6,
        "maxlevel": 8
      },
      "flee": {
        "deity": "greekfantasy:poseidon",
        "minlevel": 9,
        "maxlevel": 10
      }
    },
    "minecraft:iron_golem": {
      "hostile": {
        "deity": "greekfantasy:zeus",
        "minlevel": -9,
        "maxlevel": -4
      },
      "flee": {
        "deity": "greekfantasy:zeus",
        "minlevel": -10,
        "maxlevel": -10
      }
    },
    "minecraft:zombie": {
      "hostile": {
        "deity": "greekfantasy:hades",
        "minlevel": -10,
        "maxlevel": 9
      }
    }
  },
  "enchantment_favor_configuration": {
    "lord_of_the_sea_enchantment": { 
      "deity": "greekfantasy:poseidon",
      "minlevel": 10,
      "maxlevel": 10
    }
  },
  "special_favor_effects": [
    {
      "type": "mining_autosmelt",
      "favor_range": {
        "deity": "greekfantasy:hephaestus",
        "minlevel": 6,
        "maxlevel": 10
      },
      "chance": 0.10,
      "level_multiplier": 0.05,
      "mincooldown": 60
    },
    {
      "type": "combat_start_effect",
      "potion": {
        "Potion": "minecraft:strength",
        "Amplifier": 0,
        "Duration": 450
      },
      "favor_range": {
        "deity": "greekfantasy:ares",
        "minlevel": 7,
        "maxlevel": 10
      },
      "chance": 0.11,
      "level_multiplier": 0.03,
      "mincooldown": 160
    },
    {
      "type": "potion_bonus_effect",
      "potion": {
        "Potion": "minecraft:nausea",
        "Amplifier": 0,
        "Duration": 230
      },
      "favor_range": {
        "deity": "greekfantasy:dionysus",
        "minlevel": -2,
        "maxlevel": -10
      },
      "chance": 0.10,
      "level_multiplier": 0.04,
      "mincooldown": 200
    },
    {
      "type": "arrow_damage_multiplier",
      "multiplier": 0.75,
      "favor_range": {
        "deity": "greekfantasy:artemis",
        "minlevel": 6,
        "maxlevel": 10
      },
      "chance": 0.25,
      "level_multiplier": 0.05,
      "mincooldown": 110
    },
    {
      "type": "trading_cancel",
      "favor_range": {
        "deity": "greekfantasy:hestia",
        "minlevel": -1,
        "maxlevel": -10
      },
      "chance": 1.0,
      "level_multiplier": 0.0,
      "mincooldown": 1
    }
  ]
}
```
The above example makes the following changes:
* Entity Favor Configuration:
  * Centaurs are hostile to players who have Poseidon favor level -3 or lower
  * Gorgons are hostile to players who have Poseidon favor level -6 to 8 (they are neutral to players who have Zeus favor level -7 and lower or 9 and higher)
    * Gorgons run away from players who have Poseidon favor level 9 or higher
  * Iron golems are hostile to players who have Zeus favor level -4 to -9
    * Iron golems run away from players who have Zeus favor level -10
  * Zombies are hostile to players who have Hades favor level 9 or lower (they are neutral to players who have Hades favor level 10)
* Enchantment Favor Configuration:
  * The "Lord of the Sea" enchantment can only be used by players who have Poseidon favor level 10. The enchantment is added to a Trident by giving the item to an Altar to Poseidon at favor level 10.
* Special Favor Effects:
  * Players with Hephaestus level 6 or higher have a chance to autosmelt ores they mine
  * Players with Ares level 7 or higher have a chance to be given Strength when they enter combat
  * Players with Dionysus level -2 or lower have a chance to be given Nausea effect when drinking a potion
  * Players with Artemis level 6 or higher have a chance to shoot arrows with +75% damage
  * Players with Hestia level -1 or lower cannot trade with villagers
