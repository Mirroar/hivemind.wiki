# Traffic Management

Efficient traffic management is essential for a Screeps bot to avoid congestion, reduce CPU usage, and ensure that creeps can reach their destinations smoothly. Hivemind provides a set of movement utilities and a traffic manager to coordinate creep movement, pathfinding, and congestion avoidance.

## Key Movement Methods

- **`moveToRange(target, range, options)`**: Moves a creep within a specified range of a target. Useful for tasks like harvesting, building, or attacking from a safe distance.
- **`whenInRange(range, target, callback, options)`**: Ensures a creep is within range of a target before executing a callback. While moving, it also sets a preferred area for the creep to work in, allowing the traffic manager to push the creep around inside that area to let others pass.
- **`interRoomTravel(targetPos, allowDanger)`**: Handles multi-room navigation, allowing creeps to travel across multiple rooms, optionally avoiding dangerous areas.

## How Traffic Management Works

- The traffic manager tracks which creeps are moving and which areas are preferred for working creeps.
- When a creep uses `whenInRange`, it marks a zone around the target as its working area. Other creeps can push it to any position within this area to clear the way, reducing deadlocks and congestion.
- Cached paths and pathfinding options are used to minimize CPU usage and avoid recalculating paths every tick.
- The system can detect when creeps are stuck and will attempt to reroute or push blocking creeps as needed.

## Best Practices
- Use `moveToRange` and `whenInRange` for most movement tasks, as they integrate with the traffic manager and help avoid congestion.
- For complex or long-distance movement, use `interRoomTravel` for efficient multi-room navigation.
- Avoid using raw `moveTo` unless you have a specific reason, as it does not benefit from Hivemind's traffic management features.
- When designing roles or tasks, consider how creeps will interact in crowded areas and use preferred areas to keep traffic flowing.

## Example

```typescript
// Move a creep to work within range 3 of a controller
creep.whenInRange(3, controller, () => {
  creep.upgradeController(controller);
});
```
