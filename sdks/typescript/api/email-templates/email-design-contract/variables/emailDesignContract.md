# Variable: emailDesignContract

> `const` **emailDesignContract**: `object`

Defined in: [packages/email-templates/src/email-design-contract.ts:36](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/email-design-contract.ts#L36)

Versioned ResQ Systems email identity, tokens, layout, and presentation rules.

## Type Declaration

### fonts

> `readonly` **fonts**: `object`

#### fonts.body

> `readonly` **body**: readonly \[`"'DM Sans'"`, `"-apple-system"`, `"BlinkMacSystemFont"`, `"'Segoe UI'"`, `"Roboto"`, `"Helvetica"`, `"Arial"`, `"sans-serif"`\] = `fonts.stacks.body`

#### fonts.display

> `readonly` **display**: readonly \[`"Syne"`, `"'Helvetica Neue'"`, `"Arial"`, `"sans-serif"`\] = `fonts.stacks.display`

#### fonts.href

> `readonly` **href**: `"https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=DM+Sans:wght@400;500&family=DM+Mono:wght@500&display=swap"` = `fonts.googleFontsHref`

#### fonts.mono

> `readonly` **mono**: readonly \[`"'DM Mono'"`, `"ui-monospace"`, `"'SF Mono'"`, `"Menlo"`, `"Consolas"`, `"monospace"`\] = `fonts.stacks.mono`

### identity

> `readonly` **identity**: `object`

#### identity.brandName

> `readonly` **brandName**: `string` = `brand.name`

#### identity.descriptor

> `readonly` **descriptor**: `string` = `brand.emailDescriptor`

#### identity.legalName

> `readonly` **legalName**: `string` = `brand.legalName`

#### identity.logoSha256

> `readonly` **logoSha256**: `"f04e4334bf81acaebbfb9e57f8ee43edcfee2f8939344b11bab59f0d6093708f"` = `"f04e4334bf81acaebbfb9e57f8ee43edcfee2f8939344b11bab59f0d6093708f"`

#### identity.logoUrl

> `readonly` **logoUrl**: `string` = `brand.logo`

#### identity.privacyUrl

> `readonly` **privacyUrl**: `string` = `brand.legal.privacyUrl`

#### identity.productName

> `readonly` **productName**: `string` = `brand.productName`

#### identity.registeredAddress

> `readonly` **registeredAddress**: `string` = `brand.postalAddress`

#### identity.socials

> `readonly` **socials**: `object`

#### identity.socials.linkedin

> `readonly` **linkedin**: `string` = `brand.socials.linkedin`

#### identity.socials.x

> `readonly` **x**: `string` = `brand.socials.x`

#### identity.socials.youtube

> `readonly` **youtube**: `string` = `brand.socials.youtube`

#### identity.supportEmail

> `readonly` **supportEmail**: `string` = `brand.email.support`

#### identity.termsUrl

> `readonly` **termsUrl**: `string` = `brand.legal.termsUrl`

#### identity.websiteUrl

> `readonly` **websiteUrl**: `string` = `brand.domains.marketing`

### integrity

> `readonly` **integrity**: `object`

#### integrity.algorithm

> `readonly` **algorithm**: `"sha256"` = `"sha256"`

#### integrity.digest

> `readonly` **digest**: `"0f5e172c3ef8d2f6231a4e20c5a34fe59fe8be1d3ba61558b0c8660f327581f0"` = `emailDesignContractIntegrity`

### layout

> `readonly` **layout**: `object`

#### layout.bodyLineHeight

> `readonly` **bodyLineHeight**: `1.6` = `1.6`

#### layout.cardBorderPx

> `readonly` **cardBorderPx**: `1` = `1`

#### layout.cardWidthPx

> `readonly` **cardWidthPx**: `576` = `576`

#### layout.desktopPaddingPx

> `readonly` **desktopPaddingPx**: `40` = `40`

#### layout.minimumBodyPx

> `readonly` **minimumBodyPx**: `15` = `15`

#### layout.minimumTapPx

> `readonly` **minimumTapPx**: `44` = `44`

#### layout.mobilePaddingPx

> `readonly` **mobilePaddingPx**: `24` = `24`

#### layout.radiusPx

> `readonly` **radiusPx**: `number`

#### layout.spacing

> `readonly` **spacing**: `object`

#### layout.spacing.contentGapPx

> `readonly` **contentGapPx**: `16` = `16`

#### layout.spacing.headerBottomPx

> `readonly` **headerBottomPx**: `32` = `32`

#### layout.spacing.legalGapPx

> `readonly` **legalGapPx**: `24` = `24`

#### layout.spacing.outerVerticalPx

> `readonly` **outerVerticalPx**: `40` = `40`

#### layout.spacing.sectionGapPx

> `readonly` **sectionGapPx**: `24` = `24`

### modes

> `readonly` **modes**: `object`

#### modes.dark

> `readonly` **dark**: `object`

#### modes.dark.background

> `readonly` **background**: `"#0A0E1A"` = `colors.hex.background`

#### modes.dark.border

> `readonly` **border**: `"#1E2438"` = `colors.hex.border`

#### modes.dark.foreground

> `readonly` **foreground**: `"#F0F2FA"` = `colors.hex.foreground`

#### modes.dark.muted

> `readonly` **muted**: `"#7D8CAE"` = `colors.hex.muted`

#### modes.dark.primary

> `readonly` **primary**: `"#D43E3F"` = `colors.hex.primary`

#### modes.dark.surface

> `readonly` **surface**: `"#171C2B"` = `colors.hex.surface`

#### modes.light

> `readonly` **light**: `object`

#### modes.light.background

> `readonly` **background**: `"#E8EAF0"` = `"#E8EAF0"`

#### modes.light.border

> `readonly` **border**: `"#D8DDE7"` = `"#D8DDE7"`

#### modes.light.foreground

> `readonly` **foreground**: `"#151924"` = `"#151924"`

#### modes.light.muted

> `readonly` **muted**: `"#555F73"` = `"#555F73"`

#### modes.light.primary

> `readonly` **primary**: `"#D43E3F"` = `colors.hex.primary`

#### modes.light.surface

> `readonly` **surface**: `"#FFFFFF"` = `"#FFFFFF"`

### presentation

> `readonly` **presentation**: `object`

#### presentation.cta

> `readonly` **cta**: `object`

#### presentation.cta.fullWidth

> `readonly` **fullWidth**: `true` = `true`

#### presentation.cta.horizontalPaddingPx

> `readonly` **horizontalPaddingPx**: `24` = `24`

#### presentation.cta.minimumHeightPx

> `readonly` **minimumHeightPx**: `44` = `44`

#### presentation.cta.radiusPx

> `readonly` **radiusPx**: `number`

#### presentation.cta.uppercase

> `readonly` **uppercase**: `true` = `true`

#### presentation.footer

> `readonly` **footer**: `object`

#### presentation.footer.dividerPx

> `readonly` **dividerPx**: `1` = `1`

#### presentation.footer.fontSizePx

> `readonly` **fontSizePx**: `12` = `12`

#### presentation.footer.lineHeightPx

> `readonly` **lineHeightPx**: `20` = `20`

#### presentation.header

> `readonly` **header**: `object`

#### presentation.header.brandFontPx

> `readonly` **brandFontPx**: `20` = `20`

#### presentation.header.brandRulePx

> `readonly` **brandRulePx**: `2` = `2`

#### presentation.header.descriptorFontPx

> `readonly` **descriptorFontPx**: `10` = `10`

#### presentation.header.descriptorTrackingEm

> `readonly` **descriptorTrackingEm**: `0.16` = `0.16`

#### presentation.header.logoGapPx

> `readonly` **logoGapPx**: `12` = `12`

#### presentation.header.logoSizePx

> `readonly` **logoSizePx**: `40` = `40`

### schemaVersion

> `readonly` **schemaVersion**: `3` = `3`
