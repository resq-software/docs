# Type Alias: Overwrite\<T, U\>

> **Overwrite**\<`T`, `U`\> = `Omit`\<`T`, keyof `U`\> & `U`

Defined in: [packages/ui/src/components/picture/types.ts:34](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/picture/types.ts#L34)

`T` with any keys also present in `U` replaced by `U`'s versions.

Used to layer the Picture-specific props (`U`) over a host element's props
(`T`), letting the component's own typings win on any name collision.

## Type Parameters

### T

`T`

The base shape whose colliding members are dropped.

### U

`U`

The overriding shape; its members are kept as-is.
