# Function: stateToBattery()

> **stateToBattery**(`state`): `Pick`\<[`BatteryGaugeProps`](../../../components/battery-gauge/battery-gauge/interfaces/BatteryGaugeProps), `"percentage"` \| `"voltage"`\>

Defined in: [packages/ui/src/adapters/vda5050.ts:184](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/vda5050.ts#L184)

`State` → [BatteryGaugeProps](../../../components/battery-gauge/battery-gauge/interfaces/BatteryGaugeProps). VDA5050 reports no pack current and no
per-cell voltages, so those readouts stay blank rather than being invented.

## Parameters

### state

`Readonly`\<[`Vda5050State`](../interfaces/Vda5050State)\>

## Returns

`Pick`\<[`BatteryGaugeProps`](../../../components/battery-gauge/battery-gauge/interfaces/BatteryGaugeProps), `"percentage"` \| `"voltage"`\>
