# Spawning and Creeps

Hivemind uses a flexible spawn role system to manage the creation of creeps for different tasks. Spawn roles determine which creeps should be spawned, with what body, memory, and boosts, and use a priority system to ensure the most important creeps are spawned first.

## How Spawn Roles Work

- Each spawn role is a class that extends the base `SpawnRole` class (see `src/spawn-role/spawn-role.ts`).
- Spawn roles are registered with the `SpawnManager`, which collects spawn options from all roles each tick.
- Each spawn option includes a `role`, `priority`, and `weight`, and may include other properties (such as a preferred spawn location).
- The spawn manager evaluates all options and chooses the best one to spawn, prioritizing higher-priority and higher-weight options.
- When a creep is spawned, its memory is initialized by the spawn role, and its `role` property is set accordingly.

## Writing a New Spawn Role

To add a new spawn role, create a class that extends `SpawnRole`:

```typescript
import SpawnRole from 'spawn-role/spawn-role';

export default class MySpawnRole extends SpawnRole {
  getSpawnOptions(room: Room) {
    // Return an array of spawn options for this role
    if (room.energyAvailable > 300) {
      return [{
        role: 'myCustomRole',
        priority: 5,
        weight: 1,
      }];
    }
    return [];
  }

  getCreepBody(room: Room, option) {
    // Return the body array for the new creep
    return [WORK, CARRY, MOVE];
  }

  getCreepMemory(room: Room, option) {
    // Return the initial memory for the new creep
    return {role: 'myCustomRole'};
  }
}
```

Register your spawn role with the spawn manager (usually in container setup or [using `onGlobalReset`](Using-Callbacks.md)):

```typescript
spawnManager.registerSpawnRole('myCustomRole', new MySpawnRole());
```

## The Priority System

- Each spawn option has a `priority` value (higher is more important) and a `weight` (used to break ties).
- The spawn manager always tries to spawn the highest-priority creeps first.
- If multiple options have the same priority, the one with the highest weight is chosen.
- This ensures that critical roles (like harvesters or transporters) are always spawned before less important ones.

## Best Practices
- Use priorities to ensure your economy-critical creeps are always spawned first.
- Return an empty array from `getSpawnOptions` if no creeps of this role are needed.
- Use `getCreepBody` and `getCreepMemory` to customize the creeps for your role.
- You can use the `onSpawn` method to perform additional setup when a creep is spawned.

## Example: Real-World Spawn Role Implementation

For a more in-depth example, see the existing `HelperSpawnRole` in [`src/spawn-role/helper.ts`](https://github.com/Mirroar/hivemind/blob/master/src/spawn-role/helper.ts). This class demonstrates how to:
- Limit the number of helpers spawned based on room conditions
- Use the `BodyBuilder` class to dynamically generate an optimal creep body based on available energy and desired part ratios
- Set up initial creep memory for the spawned helper

The `BodyBuilder` utility (see [`src/creep/body-builder.ts`](https://github.com/Mirroar/hivemind/blob/master/src/creep/body-builder.ts)) is especially useful for creating flexible and efficient creep bodies. It allows you to specify part weights, movement modes, energy limits, and more, so your creeps are well-suited to their tasks and your current economy.
