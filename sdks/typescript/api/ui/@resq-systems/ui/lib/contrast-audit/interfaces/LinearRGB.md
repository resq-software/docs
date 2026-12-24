# Interface: LinearRGB

Defined in: [packages/ui/src/lib/contrast-audit.ts:20](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L20)

Linear-RGB triplet (each channel `0..1`, gamma-decoded). The
intermediate representation used by all contrast math — every
supported input format (`#hex`, `rgb()`, `hsl()`, `oklch()`,
`lab()`, `lch()`, `oklab()`, named colors) is decoded into this.

## Properties

### b

> **b**: `number`

Defined in: [packages/ui/src/lib/contrast-audit.ts:26](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L26)

Blue channel, `0..1` linear.

***

### g

> **g**: `number`

Defined in: [packages/ui/src/lib/contrast-audit.ts:24](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L24)

Green channel, `0..1` linear.

***

### r

> **r**: `number`

Defined in: [packages/ui/src/lib/contrast-audit.ts:22](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L22)

Red channel, `0..1` linear.
