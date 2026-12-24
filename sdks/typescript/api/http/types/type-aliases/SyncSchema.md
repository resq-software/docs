# Type Alias: SyncSchema\<T\>

> **SyncSchema**\<`T`\> = `Schema.Codec`\<`T`, `unknown`, `never`\>

Defined in: [packages/http/src/types.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L48)

**`Internal`**

A Schema with DecodingServices constrained to `never`, allowing synchronous decoding.
All standard built-in schemas (e.g. `Schema.Struct(...)`) satisfy this constraint.

The Encoded slot is `unknown` (not `any`): `Codec`'s encoded type parameter is
covariant, so every concrete schema — whose encoded type is a real, specific
type — still satisfies the constraint, without opening an `any` hole.

## Type Parameters

### T

`T`
