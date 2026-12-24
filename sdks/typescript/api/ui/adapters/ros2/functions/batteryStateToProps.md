# Function: batteryStateToProps()

> **batteryStateToProps**(`state`): `Pick`\<[`BatteryGaugeProps`](../../../components/battery-gauge/battery-gauge/interfaces/BatteryGaugeProps), `"percentage"` \| `"voltage"` \| `"current"` \| `"temperature"` \| `"cellVoltages"`\>

Defined in: [packages/ui/src/adapters/ros2.ts:164](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ros2.ts#L164)

`sensor_msgs/BatteryState` → [BatteryGaugeProps](../../../components/battery-gauge/battery-gauge/interfaces/BatteryGaugeProps).

ROS reports `percentage` as a 0–1 fraction; the gauge takes 0–100, so the
scaling happens here. The current sign convention already matches (negative
while discharging), so it passes through untouched.

## Parameters

### state

`Readonly`\<[`Ros2BatteryState`](../interfaces/Ros2BatteryState)\>

## Returns

`Pick`\<[`BatteryGaugeProps`](../../../components/battery-gauge/battery-gauge/interfaces/BatteryGaugeProps), `"percentage"` \| `"voltage"` \| `"current"` \| `"temperature"` \| `"cellVoltages"`\>
