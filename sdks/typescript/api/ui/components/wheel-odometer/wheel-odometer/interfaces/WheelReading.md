# Interface: WheelReading

Defined in: [packages/ui/src/components/wheel-odometer/wheel-odometer.tsx:91](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/wheel-odometer/wheel-odometer.tsx#L91)

A single wheel / track reading.

## Properties

### commanded?

> `optional` **commanded?**: `number`

Defined in: [packages/ui/src/components/wheel-odometer/wheel-odometer.tsx:97](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/wheel-odometer/wheel-odometer.tsx#L97)

Commanded velocity in m/s, when the drive controller reports it.

***

### label

> **label**: `string`

Defined in: [packages/ui/src/components/wheel-odometer/wheel-odometer.tsx:93](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/wheel-odometer/wheel-odometer.tsx#L93)

Short position label, e.g. `"FL"`, `"RR"`, `"L"`.

***

### slip?

> `optional` **slip?**: `number`

Defined in: [packages/ui/src/components/wheel-odometer/wheel-odometer.tsx:99](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/wheel-odometer/wheel-odometer.tsx#L99)

Explicit slip ratio in 0–1; derived from `commanded` when omitted.

***

### velocity

> **velocity**: `number`

Defined in: [packages/ui/src/components/wheel-odometer/wheel-odometer.tsx:95](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/wheel-odometer/wheel-odometer.tsx#L95)

Measured velocity in m/s; positive is forward.
