# Interface: ThemeAudit

Defined in: [packages/ui/src/lib/contrast-audit.ts:69](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L69)

Aggregated result of auditing one theme mode (`"dark"`, `"light"`, …).

## Properties

### allPass

> **allPass**: `boolean`

Defined in: [packages/ui/src/lib/contrast-audit.ts:75](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L75)

`true` when every result passed.

***

### mode

> **mode**: `string`

Defined in: [packages/ui/src/lib/contrast-audit.ts:71](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L71)

Theme identifier echoed back from the input.

***

### results

> **results**: [`ContrastResult`](./ContrastResult)[]

Defined in: [packages/ui/src/lib/contrast-audit.ts:73](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L73)

One [ContrastResult](./ContrastResult) per pair audited (skipping pairs whose tokens were missing).
