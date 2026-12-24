# Function: batteryStatusToProps()

> **batteryStatusToProps**(`status`): `Pick`\<[`BatteryGaugeProps`](../../../components/battery-gauge/battery-gauge/interfaces/BatteryGaugeProps), `"percentage"` \| `"voltage"` \| `"current"` \| `"temperature"` \| `"cellVoltages"`\>

Defined in: [packages/ui/src/adapters/mavlink.ts:189](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/mavlink.ts#L189)

`BATTERY_STATUS` → [BatteryGaugeProps](../../../components/battery-gauge/battery-gauge/interfaces/BatteryGaugeProps).

Pack voltage is summed from the reported cells rather than taken from a
separate field, so it always agrees with the cell strip beside it.

## Parameters

### status

`Readonly`\<[`MavlinkBatteryStatus`](../interfaces/MavlinkBatteryStatus)\>

## Returns

`Pick`\<[`BatteryGaugeProps`](../../../components/battery-gauge/battery-gauge/interfaces/BatteryGaugeProps), `"percentage"` \| `"voltage"` \| `"current"` \| `"temperature"` \| `"cellVoltages"`\>
