# Interface: DistanceResult

Defined in: [distance.ts:132](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/distance.ts#L132)

Outcome of a non-throwing distance calculation ([Distance.calculateSafe](../classes/Distance#calculatesafe)).

The [valid](#valid) flag governs the other fields: when `valid` is `true`,
`distance` holds a finite result and `error` is absent; when `valid` is
`false`, `distance` is `NaN` and `error` carries the failure message.

## Properties

### distance

> **distance**: `number`

Defined in: [distance.ts:134](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/distance.ts#L134)

The computed distance, or `NaN` when `valid` is `false`.

***

### error?

> `optional` **error?**: `string`

Defined in: [distance.ts:140](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/distance.ts#L140)

Present only when `valid` is `false`: the validation failure message.

***

### formula

> **formula**: [`DistanceFormula`](../type-aliases/DistanceFormula)

Defined in: [distance.ts:136](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/distance.ts#L136)

The formula that was requested (echoed back regardless of outcome).

***

### valid

> **valid**: `boolean`

Defined in: [distance.ts:138](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/distance.ts#L138)

`true` if the calculation succeeded; see the field constraints above.
