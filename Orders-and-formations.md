# Orders and formations

## Movement

A plain right-click replaces the current route. To send a squad across a bridge and on to a village, select the squad and place three points.

1. **Right-click** the near end of the bridge.
2. **Shift + right-click** the far end.
3. **Shift + right-click** the village.

If only the last point remains, check that you held Shift for every click after the first. In 0.1.0-beta.3 a delayed map update can also hide queued points. The display fix is in 0.1.0-beta.4.

A route can hold up to 128 waypoints. Once the queue is full, wait for the squad to reach a point before adding another.

Without a formation, the route advances when at least 80% of the commanded troops are within the configured arrival radius of the waypoint. The default radius is 5 blocks, with a minimum of 4 to match Recruits' movement tolerance. The squad centre alone does not count as arrival.

With a formation, at least 80% must reach their assigned formation slots before the route advances.

With `continueMoveInCombat` enabled (the default), an explicit move order takes priority over combat movement, including mounted charges. There is no need to switch to passive behaviour. The selected aggression setting remains unchanged.

Press **H** or use Halt on the command bar to cancel the active movement order.

## Order feedback

The selection panel and squad tooltips show the current order state:

| State | Meaning |
| --- | --- |
| Moving | Following the route |
| Finding a route | No recent progress; recovery attempts are being made |
| Pursuing | Following an attack target |
| In position | Reached the final waypoint or made contact with an attack target; this does not mean the enemy has been defeated |
| Route blocked | Movement halted after the progress timeout |
| Target lost | Pursuit stopped because the target is no longer available or visible |

Progress means getting closer to the destination or assigned formation slots. Walking in circles does not reset the timer. After 5 seconds without progress, the order starts recovery attempts, up to three in total. After 45 seconds without progress, movement halts. The blocked route is shown in red and its status remains for 20 seconds. Arrival status remains for 5 seconds.

Issue a new order to replace a blocked route, or press **H** to clear it.

## Attacking

Right-click a foreign squad marker and choose **Attack**. Recruits will not accept an attack order against their owner or an ally.

While a pursuit is active, the server checks current scouting visibility once per second, including while the map is closed. It follows only currently visible members of the target squad. If contact is lost, the recruits halt and show **Target lost** for 20 seconds instead of continuing to track hidden coordinates. The same rule applies when attacking compatible map objects.

Ranged recruits move to a shooting position that preserves their intended distance from the target.

## Facing

Press **R** or select Face on the command bar, then right-click the direction the formation should face. Select Face again to return to normal movement orders.

## Formations

Click the formation button or use **Q** and **E** to choose between the formations provided by Villager Recruits:

- None
- Line
- Square
- Triangle
- Hollow circle
- Hollow square
- V formation
- Circle
- Movement

The chosen formation is used by new move and face orders.

**Tight** reduces the space between recruits. **Hold formation** keeps them at their assigned positions after the formation is set.

## Standing orders

The command bar can change these Villager Recruits settings for the current selection:

- Neutral, aggressive, raid or passive behaviour
- Raise or lower shields
- Fire at will or hold fire
