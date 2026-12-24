# Function: runContrastAudit()

> **runContrastAudit**(`themes`, `pairs?`): `object`

Defined in: [packages/ui/src/lib/contrast-audit.ts:699](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L699)

Run [auditTheme](./auditTheme) across every theme in `themes` and return
an aggregate decision plus per-theme details.

## Parameters

### themes

`Record`\<`string`, [`ColorTokens`](../type-aliases/ColorTokens)\>

Map of `mode → ColorTokens` (e.g. the output of
  [extractTokensFromCSS](./extractTokensFromCSS)).

### pairs?

[`ContrastPair`](../interfaces/ContrastPair)[] = `DEFAULT_PAIRS`

Contrast pairs to enforce. Defaults to
  [DEFAULT\_PAIRS](../variables/DEFAULT_PAIRS).

## Returns

`object`

`{ globalPass, audits }` — `globalPass` is `true` only
  when every theme passes every pair.

### audits

> **audits**: [`ThemeAudit`](../interfaces/ThemeAudit)[]

### globalPass

> **globalPass**: `boolean`

## Throws

Propagated from [auditTheme](./auditTheme)/[toLinearRGB](./toLinearRGB) when
  any present token holds an unsupported color string.
