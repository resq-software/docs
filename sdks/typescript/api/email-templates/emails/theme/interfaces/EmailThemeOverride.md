# Interface: EmailThemeOverride

Defined in: [packages/email-templates/src/emails/theme.tsx:113](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L113)

A partial theme a consumer supplies to rebrand; unset keys fall back to the
base. All object fields are **shallow**-merged over the base one level deep (see
[resolveEmailTheme](../functions/resolveEmailTheme)), so supplying `colors` replaces only the named color
tokens, not the whole palette.

## Properties

### colors?

> `optional` **colors?**: `Record`\<`string`, `string`\>

Defined in: [packages/email-templates/src/emails/theme.tsx:115](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L115)

Color tokens to override (email-safe hex); merged over the base palette.

***

### darkColors?

> `optional` **darkColors?**: `Partial`\<[`EmailShellColors`](./EmailShellColors)\>

Defined in: [packages/email-templates/src/emails/theme.tsx:117](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L117)

Dark-mode shell color overrides, merged independently over the base mode.

***

### fonts?

> `optional` **fonts?**: `Partial`\<[`EmailThemeFonts`](./EmailThemeFonts)\>

Defined in: [packages/email-templates/src/emails/theme.tsx:119](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L119)

Font stacks to override; unspecified stacks keep the base.

***

### fontsHref?

> `optional` **fontsHref?**: `string` \| `null`

Defined in: [packages/email-templates/src/emails/theme.tsx:123](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L123)

Replace the webfont `<link>` href, or pass `null` to drop it entirely.

***

### org?

> `optional` **org?**: `Partial`\<[`EmailOrgIdentity`](./EmailOrgIdentity)\>

Defined in: [packages/email-templates/src/emails/theme.tsx:121](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L121)

Override organization identity fields (shallow-merged over the base).
