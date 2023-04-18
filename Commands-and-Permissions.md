| Command | Permission | Description |
| --- | --- | --- |
| `/setspawn [SpawnName] <Priority>` | neospawnpoints.setspawn | Sets a spawn point at the location you're standing at. Priority defaults to 0 if not included. |
| `/delspawn [SpawnName]` | neospawnpoints.delspawn | Deletes an existing spawn point. |
| `/nsp reload` `/neospawnpoints reload` | neospawnpoints.reload | Reloads the plugin. |
| `/spawn` | neospawnpoints.spawn | Teleports you to the highest priority spawn point that you have permission for. If multiple spawn points are the highest priority, it will randomly select one of them. |
| `/spawn [player] <SpawnName>` | neospawnpoints.spawn.other | If "SpawnName" is not defined, this teleports the specified player to the highest priority spawn point that they have permission for. If multiple spawn points are the highest priority, it will randomly select one of them. Otherwise, this will teleport the player to the spawn specified. |
| `/spawn all <SpawnName>` | neospawnpoints.spawn.all | Teleports ALL players to their spawnpoint if "SpawnName" is not defined. Otherwise, teleports all players to spawn. |
| | neospawnpoints.spawn.[SpawnName] | The permission to give a player access to a spawn. |

You require both `neospawnpoints.spawn` and `neospawnpoints.spawn.other` to use other permission commands.