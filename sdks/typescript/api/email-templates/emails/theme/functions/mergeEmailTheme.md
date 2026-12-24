# Function: mergeEmailTheme()

> **mergeEmailTheme**(`override?`): [`EmailTheme`](../interfaces/EmailTheme)

Defined in: [packages/email-templates/src/emails/theme.tsx:234](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L234)

Merge an override onto the default ResQ Systems theme.

Pure convenience wrapper over [resolveEmailTheme](./resolveEmailTheme) with
[defaultEmailTheme](../variables/defaultEmailTheme) as the base.

## Parameters

### override?

[`EmailThemeOverride`](../interfaces/EmailThemeOverride)

Fields to overlay on the default theme.

## Returns

[`EmailTheme`](../interfaces/EmailTheme)

The resolved theme.
