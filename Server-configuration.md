# Server configuration

Server settings are stored in `recruitsrtscommand-server.toml` inside the world's `serverconfig` directory.

| Setting | Default | Range | Effect |
| --- | ---: | ---: | --- |
| `commandRadiusBlocks` | 512 | 32–4096 | Maximum horizontal distance between the commander and a squad anchor for RTS orders |
| `arrivalDistanceBlocks` | 5.0 | 4.0–32.0 | Arrival radius for individual troops; at least 80% must arrive before advancing a waypoint without a formation |
| `repathIntervalTicks` | 80 | 20–400 | Interval for regular move-order refreshes while marching without a formation; stalled orders use separate recovery attempts |
| `continueMoveInCombat` | true | — | Give map movement priority over combat movement without changing aggression settings; when false, combat cancels the active route |
| `scoutingEnabled` | true | — | Only show foreign and patrol recruits when the player or their recruits can see them |
| `sightRangeBlocks` | 96 | 8–1024 | Detection range used while scouting is enabled |
| `strangerHealthVisible` | false | — | Show health information for foreign and patrol recruits |

Changes apply to that world or server.

The minimum arrival radius is 4 blocks because Recruits' own movement task stops near its target rather than on the exact block centre. Formation arrival uses the recruits' assigned slots instead of this radius.

## Scouting

Detection uses horizontal distance from the player or their own troops in the current dimension. It does not perform a terrain line-of-sight check.

- The player and ordinary recruits use `sightRangeBlocks`.
- Mounted recruits have 1.5 times that range.
- Scouts have 2.5 times that range, including when mounted.

Only the visible members of a foreign squad are sent to the map. With scouting disabled, foreign troops are not filtered by detection range, but the separate health-privacy setting still applies.

Active pursuits recheck current visibility even when the tactical map is closed. When scouting is enabled, losing contact stops pursuit rather than revealing a hidden target's current position.

## Fixed limits

- Recruits can follow up to 128 waypoints. Siegeworks engines accept up to 16. You must also be within 200 blocks of the engine to issue orders.
- Fire-zone radii up to 48 blocks on each axis.
- Map snapshot requests accepted at most once every 5 server ticks per player.
- Stalled movement makes up to three recovery attempts and halts after 900 ticks without progress (45 seconds at 20 TPS).
