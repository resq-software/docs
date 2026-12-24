# Function: teleopToTwist()

> **teleopToTwist**(`command`, `scale`): [`Ros2Twist`](../interfaces/Ros2Twist)

Defined in: [packages/ui/src/adapters/ros2.ts:236](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ros2.ts#L236)

[TeleopVector](../../../components/teleop-pad/teleop-pad/interfaces/TeleopVector) → `geometry_msgs/Twist`, scaling the normalized ±1 axes
into real units. This is the one mapper that runs *outbound*: the pad emits
normalized values precisely so the caller owns the speed limits.

## Parameters

### command

`Readonly`\<[`TeleopVector`](../../../components/teleop-pad/teleop-pad/interfaces/TeleopVector)\>

### scale

`Readonly`\<\{ `angular`: `number`; `linear`: `number`; \}\>

## Returns

[`Ros2Twist`](../interfaces/Ros2Twist)

## Example

```ts
publish(teleopToTwist(command, { angular: 2, linear: 1.5 }));
```
