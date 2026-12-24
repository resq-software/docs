# Interface: EmailThemeFonts

Defined in: [packages/email-templates/src/emails/theme.tsx:39](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L39)

Font stacks the theme exposes to Tailwind's `fontFamily` extension. Each array
is a CSS font-family stack in priority order (preferred face first, generic
fallback last); multi-word names are pre-quoted so they drop straight into a
`font-family` value.

## Properties

### display

> **display**: `string`[]

Defined in: [packages/email-templates/src/emails/theme.tsx:41](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L41)

Stack for display/heading text.

***

### mono

> **mono**: `string`[]

Defined in: [packages/email-templates/src/emails/theme.tsx:45](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L45)

Stack for monospace text (codes, metadata).

***

### sans

> **sans**: `string`[]

Defined in: [packages/email-templates/src/emails/theme.tsx:43](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L43)

Stack for body/sans text.
