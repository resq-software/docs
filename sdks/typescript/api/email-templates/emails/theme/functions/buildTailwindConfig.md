# Function: buildTailwindConfig()

> **buildTailwindConfig**(`theme`): `object`

Defined in: [packages/email-templates/src/emails/theme.tsx:248](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L248)

Build the `<Tailwind config>` object from a resolved theme.

Pure — projects the theme's colors and font stacks into a Tailwind
`theme.extend` config atop the pixel-based preset (email clients need px units,
not rem).

## Parameters

### theme

[`EmailTheme`](../interfaces/EmailTheme)

The resolved theme to project.

## Returns

`object`

The config object to pass to react-email's `<Tailwind>`.

### presets

> **presets**: `TailwindConfig`[]

### theme

> **theme**: `object`

#### theme.extend

> **extend**: `object`

#### theme.extend.colors

> **colors**: `object`

##### Index Signature

\[`key`: `string`\]: `string`

#### theme.extend.fontFamily

> **fontFamily**: `object`

#### theme.extend.fontFamily.display

> **display**: `string`[]

#### theme.extend.fontFamily.mono

> **mono**: `string`[]

#### theme.extend.fontFamily.sans

> **sans**: `string`[]
