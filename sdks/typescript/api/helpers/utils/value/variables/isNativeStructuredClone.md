# Variable: isNativeStructuredClone

> `const` **isNativeStructuredClone**: `boolean`

Defined in: [packages/helpers/src/utils/value.ts:108](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/value.ts#L108)

**`Internal`**

Whether the current environment has native structuredClone support.

Resolved once at module load. When `false`, [structuredClone](./structuredClone) uses the
JSON fallback with all its limitations (no `Date`/`Map`/`Set`/functions, throws
on cycles and `BigInt`) — branch on this when clone fidelity matters.

## Returns

True if using native structuredClone, false if using JSON fallback.
