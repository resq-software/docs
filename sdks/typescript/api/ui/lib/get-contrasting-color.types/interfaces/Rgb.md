# Interface: Rgb

Defined in: [packages/ui/src/lib/get-contrasting-color.types.ts:43](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/get-contrasting-color.types.ts#L43)

A parsed, in-gamut RGB triple.

Fallibility is expressed at the boundary — parsers return `Rgb | null` — not
baked into this type. A value of type `Rgb` is therefore always a valid color,
so downstream code never has to re-check for `null`.

## Properties

### b

> `readonly` **b**: [`Channel`](../type-aliases/Channel)

Defined in: [packages/ui/src/lib/get-contrasting-color.types.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/get-contrasting-color.types.ts#L46)

***

### g

> `readonly` **g**: [`Channel`](../type-aliases/Channel)

Defined in: [packages/ui/src/lib/get-contrasting-color.types.ts:45](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/get-contrasting-color.types.ts#L45)

***

### r

> `readonly` **r**: [`Channel`](../type-aliases/Channel)

Defined in: [packages/ui/src/lib/get-contrasting-color.types.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/get-contrasting-color.types.ts#L44)
