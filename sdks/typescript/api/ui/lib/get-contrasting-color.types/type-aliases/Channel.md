# Type Alias: Channel

> **Channel** = `NumberRange`\<`0`, `255`\>

Defined in: [packages/ui/src/lib/get-contrasting-color.types.ts:34](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/get-contrasting-color.types.ts#L34)

A single 8-bit color channel: an integer in the **inclusive** range `0–255`.

Modeled with NumberRange so the compiler rejects out-of-gamut literals
(`{ r: 256 }` is a type error), while any parsed value is normalized through
a channel constructor at the boundary.
