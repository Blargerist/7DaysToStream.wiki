| Type | Parameters | Info |
| :---: | :---: | :---: |
| `"command"` | `"command": "say 'Hello World'"` Command to run. | Runs a command. |
| `"spawn_entity"` | `"entity": "zombieBusinessMan"` Entity to spawn. `"count": "2"` Supports math operations and variables from the condition of the event. `"minDistance": 5` Minimum distance to spawn the entity. Default 25. `"maxDistance": 15` Maximum distance to spawn the entity. Default 50. `"mustSpawnOnGround": false` Whether the entity can spawn in the air. Default false. `"bodyDamage": 31` Sets the body damage flags for the entity. See below. `"maxLifetime": 30` Sets the max lifetime of the entity in seconds. Is set on fire and killed after time runs out. | Spawns an entity near the player. |
| `"give_item"` | `"item": "ammo9mmBulletBall"` Item to give. `"count": "16"` Supports math operations and variables from the condition of the event. `"minQuality": 1` Minimum quality for the item. Default 1. `"maxQuality": 6` Maximum quality for the item. Default 6. | Gives an item to the player. |
| `"next_bloodmoon"` |  | Skips to the next bloodmoon day at 10pm. |
| `"next_morning"` |  | Skips to the next morning at 4am. |
| `"next_night"` |  | Skips to the next night at 10pm. |
| '"meteor"' | `"count": "5"` Supports math operations and variables from the condition of the event. `"minDistance": 5` Minimum distance to spawn the meteor horizontally. Default 10. `"maxDistance": 15` Maximum distance to spawn the meteor horizontally. Default 50. | Spawns a "meteor" nearby which falls to the ground and explodes. With how much lag falling blocks can cause, I suggest not spawning too many at once. |
| `"use_item"` |  | Uses and releases the left click action on the item currently held by the player. This includes fists. |
| `"fill_health"` |  | Fills the health/max health of the player. |
| `"fill_water"` |  | Fills the water of the player. |
| `"fill_stamina"` |  | Fills the stamina/max stamina/food of the player. Max stamina and food are the same internally, and so must be done together. |
| `"push"` | `"magnitude": 2` Strength of the push. 1 is equivalent to a jump. Default 1. | Pushes the player in a random direction. |
| `"sound"` | `"sound": "bearalert"` The sound to play. | Plays a sound behind the player. Is randomized a bit in distance/direction. |


### Body Damage Flags
Flags can be added together to use multiple at once. For instance, 31 would be both `No Head` and `No Arms`.

| Flag | Value |
| :---: | :---: |
| No Head | `1` |
| No Upper Left Arm | `2` |
| No Lower Left Arm | `4` |
| No Upper Right Arm | `8` |
| No Lower Right Arm | `16` |
| No Arms | `30` |
| No Upper Left Leg | `32` |
| No Lower Left Leg | `64` |
| No Upper Right Leg | `128` |
| No Lower Right Leg | `256` |
| No Legs | `480` |
| Crippled Left Leg | `4096` |
| Crippled Right Leg | `8192` |


### Weighted Actions
Actions can be weighted by using `"weight": 1`. All weighted actions in an event will be rolled, and a single one will be chosen. The higher the weight, the higher the chance. There can be both normal and weighted actions in a single event.