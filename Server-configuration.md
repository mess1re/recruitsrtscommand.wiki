# Server configuration

Server settings are stored in `recruitsrtscommand-server.toml` inside the world's `serverconfig` directory.

| Setting | Default | Range | Effect |
| --- | ---: | ---: | --- |
| `commandRadiusBlocks` | 512 | 32–4096 | Maximum horizontal distance between the commander and a squad anchor for RTS orders |
| `arrivalDistanceBlocks` | 5.0 | 1.0–32.0 | How close a squad centre must be to a waypoint before moving to the next one |
| `repathIntervalTicks` | 80 | 20–400 | How often an active move order is issued again while the squad is marching |
| `continueMoveInCombat` | true | — | Keep following map movement orders while recruits are in combat |
| `scoutingEnabled` | true | — | Only show foreign and patrol recruits when the player or their recruits can see them |
| `sightRangeBlocks` | 96 | 8–1024 | Detection range used while scouting is enabled |
| `strangerHealthVisible` | false | — | Show health information for foreign and patrol recruits |

Changes apply to that world or server.
