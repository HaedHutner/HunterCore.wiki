# Hunter Skills
A module to introduce basic skill-casting abilities for players

## Commands

### Base Commands

| Aliases       | Permission                  | Description                                                     |
|---------------|-----------------------------|-----------------------------------------------------------------|
| `/skill`      | `hunterskills.skill.base`  | Does nothing                                                    |
| `/skill cast` | `hunterskills.skill.cast`  | Casts a given skill. You must have permission to use the skill. |
| `/effect`     | `hunterskills.effect.base` | Does nothing                                                    |

### Admin Commands

| Aliases                               | Permission                    | Description                           |
|---------------------------------------|-------------------------------|---------------------------------------|
| `/effect apply <player> <effect-id>`  | `hunterskills.effect.apply`  | Applies an effect to another player   |
| `/effect remove <player> <effect-id>` | `hunterskills.effect.remove` | Removes an effect from another player |