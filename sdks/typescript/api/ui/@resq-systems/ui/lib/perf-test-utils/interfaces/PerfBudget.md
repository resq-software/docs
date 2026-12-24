# Interface: PerfBudget

Defined in: [packages/ui/src/lib/perf-test-utils.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L64)

Thresholds matching the Storybook Performance panel "good" ranges.

## Properties

### maxDomNodes

> **maxDomNodes**: `number`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L66)

Max DOM element count (Memory & Rendering panel). Default: 800.

***

### maxElementNodes

> **maxElementNodes**: `number`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:70](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L70)

Max React element count in a single component tree. Default: 200.

***

### maxInlineStyles

> **maxInlineStyles**: `number`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:72](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L72)

Max inline `style` props allowed (Style Writes). Default: 0.

***

### maxNestingDepth

> **maxNestingDepth**: `number`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L68)

Max nesting depth. Default: 12.

***

### maxWillChange

> **maxWillChange**: `number`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:74](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L74)

Max `will-change` declarations (Frame Timing). Default: 3.
