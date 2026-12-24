# Function: buildDarkModeCss()

> **buildDarkModeCss**(`theme`): `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:204](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L204)

Build the narrowly scoped dark-mode enhancement for the shared email shell.

Every interpolated token is validated as a six-digit hex color first, so a
consumer override cannot inject declarations or selectors into the stylesheet.

## Parameters

### theme

[`EmailTheme`](../interfaces/EmailTheme)

The resolved theme whose dark shell roles should be authored.

## Returns

`string`

A deterministic `prefers-color-scheme: dark` stylesheet.
