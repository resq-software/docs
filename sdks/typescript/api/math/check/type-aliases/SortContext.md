# Type Alias: SortContext

> **SortContext** = `ReadonlyMap`\<`string`, [`Sort`](../../value/type-aliases/Sort)\>

Defined in: [packages/math/src/check.ts:43](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/check.ts#L43)

Maps names to their known [Sort](../../value/type-aliases/Sort) in the current scope. Keys are plain
variable names, plus synthetic dotted/call paths (`"obj.prop"`, `"f()"`) that
let the checker resolve member-access and call-return sorts statically — see
`getMemberPath`. A referenced name with no entry is reported as an unbound
`SortError` rather than assumed.
