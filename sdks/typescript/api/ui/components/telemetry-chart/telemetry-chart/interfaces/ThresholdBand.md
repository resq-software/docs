# Interface: ThresholdBand

Defined in: [packages/ui/src/components/telemetry-chart/telemetry-chart.tsx:116](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/telemetry-chart/telemetry-chart.tsx#L116)

A shaded region of the value axis, e.g. "above 46 volts is critical".

## Properties

### from?

> `optional` **from?**: `number`

Defined in: [packages/ui/src/components/telemetry-chart/telemetry-chart.tsx:118](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/telemetry-chart/telemetry-chart.tsx#L118)

Lower edge; omit for an open-ended band running to the axis minimum.

***

### severity

> **severity**: `"critical"` \| `"warning"`

Defined in: [packages/ui/src/components/telemetry-chart/telemetry-chart.tsx:121](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/telemetry-chart/telemetry-chart.tsx#L121)

***

### to?

> `optional` **to?**: `number`

Defined in: [packages/ui/src/components/telemetry-chart/telemetry-chart.tsx:120](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/telemetry-chart/telemetry-chart.tsx#L120)

Upper edge; omit for an open-ended band running to the axis maximum.
