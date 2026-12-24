# Type Alias: ConsentState

> **ConsentState** = [`ConsentDecision`](./ConsentDecision) \| `"unset"`

Defined in: [consent.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/consent.ts#L40)

The visitor's consent state. `"unset"` means no decision yet, which is
treated exactly like `"denied"`: nothing loads.
