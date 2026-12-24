# Interface: PerfViolation

Defined in: [packages/ui/src/lib/perf-test-utils.ts:43](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L43)

A single performance violation with category mapping.

## Properties

### category

> **category**: `"frame-timing"` \| `"layout-stability"` \| `"react-performance"` \| `"dom-nodes"` \| `"style-writes"` \| `"input-responsiveness"` \| `"element-timing"`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:45](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L45)

Which perf panel category this maps to.

***

### match?

> `optional` **match?**: `string`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:58](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L58)

The offending substring, when the rule matched a specific literal; absent for count/threshold rules that have no single culprit.

***

### message

> **message**: `string`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:56](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L56)

Human-readable, file-prefixed explanation for reports.

***

### rule

> **rule**: `string`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L54)

Stable machine-readable rule id (e.g. `"no-transition-all"`).

***

### severity

> **severity**: `"warning"` \| `"error"`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L60)

Severity: 'error' blocks CI, 'warning' shows up in reports.
