# Interface: ReactLikeElement

Defined in: [packages/ui/src/lib/perf-test-utils.ts:23](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L23)

Minimal shape of a React element for tree-walking assertions.

## Properties

### props?

> `optional` **props?**: `object`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:25](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L25)

#### Index Signature

\[`key`: `string`\]: `unknown`

#### children?

> `optional` **children?**: `ReactChildren`

#### className?

> `optional` **className?**: `string`

#### style?

> `optional` **style?**: `Record`\<`string`, `unknown`\>

***

### type

> **type**: `string` \| ((...`args`) =&gt; `unknown`) \| \{ `$$typeof?`: `symbol`; \}

Defined in: [packages/ui/src/lib/perf-test-utils.ts:24](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L24)
