# Function: toLinearRGB()

> **toLinearRGB**(`raw`): [`LinearRGB`](../interfaces/LinearRGB)

Defined in: [packages/ui/src/lib/contrast-audit.ts:434](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L434)

Decode any supported CSS color string into [LinearRGB](../interfaces/LinearRGB).

Supported inputs (case-insensitive): named colors, `#hex` (3/4/6/8
digits, with or without `#`), `rgb()` / `rgba()`, `hsl()` /
`hsla()`, `oklch()`, `oklab()`, `lab()`, `lch()`.

Pure and deterministic — no I/O or shared state; the same string always
decodes to the same triplet.

## Parameters

### raw

`string`

## Returns

[`LinearRGB`](../interfaces/LinearRGB)

## Throws

When `raw` (after trimming/lowercasing) matches no supported
  format. The message embeds the offending value.
