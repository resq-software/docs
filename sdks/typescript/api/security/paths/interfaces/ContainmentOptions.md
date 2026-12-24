# Interface: ContainmentOptions

Defined in: [paths.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/paths.ts#L40)

Options for [resolveContainedPath](../functions/resolveContainedPath).

## Properties

### allowBaseItself?

> `readonly` `optional` **allowBaseItself?**: `boolean`

Defined in: [paths.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/paths.ts#L46)

Treat the base directory itself as an acceptable result. Defaults to `true`.
Pass `false` when the caller requires a path strictly *inside* the base — an
upload target, say, rather than a listing root.
