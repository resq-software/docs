# Interface: MavlinkBatteryStatus

Defined in: [packages/ui/src/adapters/mavlink.ts:93](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/mavlink.ts#L93)

Minimal `BATTERY_STATUS`.

## Properties

### battery\_remaining?

> `optional` **battery\_remaining?**: `number`

Defined in: [packages/ui/src/adapters/mavlink.ts:99](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/mavlink.ts#L99)

Remaining charge as a whole percentage; `-1` unknown.

***

### current\_battery?

> `optional` **current\_battery?**: `number`

Defined in: [packages/ui/src/adapters/mavlink.ts:97](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/mavlink.ts#L97)

Battery current in centiamps, positive while discharging; `-1` unknown.

***

### temperature?

> `optional` **temperature?**: `number`

Defined in: [packages/ui/src/adapters/mavlink.ts:101](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/mavlink.ts#L101)

Temperature in centi-degrees Celsius; `INT16_MAX` unknown.

***

### voltages?

> `optional` **voltages?**: readonly `number`[]

Defined in: [packages/ui/src/adapters/mavlink.ts:95](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/mavlink.ts#L95)

Per-cell voltages in millivolts; `UINT16_MAX` marks an absent cell.
