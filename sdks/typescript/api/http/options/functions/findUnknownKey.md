# Function: findUnknownKey()

> **findUnknownKey**(`value`, `allowed`): \{ `key`: `string`; \} \| `"unreadable"` \| `undefined`

Defined in: [packages/http/src/options.ts:329](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L329)

**`Internal`**

The first key of `value`, own or inherited, enumerable or not, that is not in
`allowed`, found without evaluating a getter: `Object.keys` would miss a
misspelt getter on a class (`get clientspan()`), a non-enumerable key and an
inherited one, and let the typo through as the default. On each prototype a
`constructor` is skipped, and on the chain's root (a prototype whose own
prototype is `null`) the keys every `Object.prototype` has, so an object from
another realm is read like one from this one. Symbol keys are skipped.

## Parameters

### value

`object`

### allowed

readonly `string`[]

## Returns

\{ `key`: `string`; \} \| `"unreadable"` \| `undefined`

The key, `undefined` when there is none, or `"unreadable"` when a key
  list or prototype cannot be read (a revoked `Proxy`, a trap that throws) or
  the chain is longer than MAX\_PROTOTYPE\_DEPTH.
