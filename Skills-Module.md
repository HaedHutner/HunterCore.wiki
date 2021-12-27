# Hunter Skills
A module to introduce basic skill-casting abilities for players

## Commands

# Skills (`/skill`)

|Command|Permission|Description|
|-|-|-|
|`/skill cast <skill-name> [arguments...]`|`atherysskills.skill.cast`|Casts a skill with the provided name, if any exists. The optional arguments may or may not be used, this depends on the implementation of the skill.|

# Effects (`/effect`)

The effects command is intended for use primarily for debugging. Effects can be used by skills to accomplish many different goals, and are regarded as a part of a skill's implementation rather than a standalone gameplay element. Nevertheless, here are the commands:

|Command|Permission|Description|
|-|-|-|
|`/effect apply <player> <effect-id>`|`atherysskills.effect.apply`|Applies an effect to a player, if any with the provided id exists|
|`/effect remove <player> <effect-id>`|`atherysskills.effect.remove`|Removes an effect from a player, if the player has an effect on them with the provided id|