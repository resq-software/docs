# Interface: EmailTheme

Defined in: [packages/email-templates/src/emails/theme.tsx:94](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L94)

The full, resolved theme every template renders against.

## Properties

### colors

> **colors**: `Record`\<`string`, `string`\>

Defined in: [packages/email-templates/src/emails/theme.tsx:96](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L96)

Color tokens → Tailwind `theme.extend.colors` (email-safe hex).

***

### darkColors

> **darkColors**: [`EmailShellColors`](./EmailShellColors)

Defined in: [packages/email-templates/src/emails/theme.tsx:98](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L98)

Dark-mode shell colors applied through the authored media query.

***

### fonts

> **fonts**: [`EmailThemeFonts`](./EmailThemeFonts)

Defined in: [packages/email-templates/src/emails/theme.tsx:100](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L100)

Font stacks → Tailwind `theme.extend.fontFamily` (pre-quoted multi-word names).

***

### fontsHref?

> `optional` **fontsHref?**: `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:104](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L104)

Optional stylesheet `<link>` injected in `<Head>` for brand webfonts.

***

### org

> **org**: [`EmailOrgIdentity`](./EmailOrgIdentity)

Defined in: [packages/email-templates/src/emails/theme.tsx:102](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L102)

Organization identity for header lockup, signatures, and legal footer.
