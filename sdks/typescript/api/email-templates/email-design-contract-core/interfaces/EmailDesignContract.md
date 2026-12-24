# Interface: EmailDesignContract

Defined in: [packages/email-templates/src/email-design-contract-core.ts:117](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/email-design-contract-core.ts#L117)

Public contract shape, including the digest of all core values.

## Extends

- [`EmailDesignContractCore`](./EmailDesignContractCore)

## Properties

### fonts

> `readonly` **fonts**: `object`

Defined in: [packages/email-templates/src/email-design-contract-core.ts:69](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/email-design-contract-core.ts#L69)

#### body

> `readonly` **body**: readonly `string`[]

#### display

> `readonly` **display**: readonly `string`[]

#### href?

> `readonly` `optional` **href?**: `string`

#### mono

> `readonly` **mono**: readonly `string`[]

#### Inherited from

[`EmailDesignContractCore`](./EmailDesignContractCore).[`fonts`](./EmailDesignContractCore#fonts)

***

### identity

> `readonly` **identity**: `object`

Defined in: [packages/email-templates/src/email-design-contract-core.ts:41](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/email-design-contract-core.ts#L41)

#### brandName

> `readonly` **brandName**: `string`

#### descriptor

> `readonly` **descriptor**: `string`

#### legalName

> `readonly` **legalName**: `string`

#### logoSha256

> `readonly` **logoSha256**: `string`

#### logoUrl

> `readonly` **logoUrl**: `string`

#### privacyUrl

> `readonly` **privacyUrl**: `string`

#### productName

> `readonly` **productName**: `string`

#### registeredAddress

> `readonly` **registeredAddress**: `string`

#### socials

> `readonly` **socials**: `object`

Public profile URLs an email footer may link to. Deliberately only the
marketing-facing profiles: `xHandle` is meta-tag syntax rather than a
URL, and `github` is a developer surface that does not belong in a
marketing footer.

##### socials.linkedin

> `readonly` **linkedin**: `string`

##### socials.x

> `readonly` **x**: `string`

##### socials.youtube

> `readonly` **youtube**: `string`

#### supportEmail

> `readonly` **supportEmail**: `string`

#### termsUrl

> `readonly` **termsUrl**: `string`

#### websiteUrl

> `readonly` **websiteUrl**: `string`

#### Inherited from

[`EmailDesignContractCore`](./EmailDesignContractCore).[`identity`](./EmailDesignContractCore#identity)

***

### integrity

> `readonly` **integrity**: `object`

Defined in: [packages/email-templates/src/email-design-contract-core.ts:118](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/email-design-contract-core.ts#L118)

#### algorithm

> `readonly` **algorithm**: `"sha256"`

#### digest

> `readonly` **digest**: `string`

***

### layout

> `readonly` **layout**: `object`

Defined in: [packages/email-templates/src/email-design-contract-core.ts:75](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/email-design-contract-core.ts#L75)

#### bodyLineHeight

> `readonly` **bodyLineHeight**: `number`

#### cardBorderPx

> `readonly` **cardBorderPx**: `number`

#### cardWidthPx

> `readonly` **cardWidthPx**: `number`

#### desktopPaddingPx

> `readonly` **desktopPaddingPx**: `number`

#### minimumBodyPx

> `readonly` **minimumBodyPx**: `number`

#### minimumTapPx

> `readonly` **minimumTapPx**: `number`

#### mobilePaddingPx

> `readonly` **mobilePaddingPx**: `number`

#### radiusPx

> `readonly` **radiusPx**: `number`

#### spacing

> `readonly` **spacing**: `object`

##### spacing.contentGapPx

> `readonly` **contentGapPx**: `number`

##### spacing.headerBottomPx

> `readonly` **headerBottomPx**: `number`

##### spacing.legalGapPx

> `readonly` **legalGapPx**: `number`

##### spacing.outerVerticalPx

> `readonly` **outerVerticalPx**: `number`

##### spacing.sectionGapPx

> `readonly` **sectionGapPx**: `number`

#### Inherited from

[`EmailDesignContractCore`](./EmailDesignContractCore).[`layout`](./EmailDesignContractCore#layout)

***

### modes

> `readonly` **modes**: `object`

Defined in: [packages/email-templates/src/email-design-contract-core.ts:65](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/email-design-contract-core.ts#L65)

#### dark

> `readonly` **dark**: [`EmailModeColors`](./EmailModeColors)

#### light

> `readonly` **light**: [`EmailModeColors`](./EmailModeColors)

#### Inherited from

[`EmailDesignContractCore`](./EmailDesignContractCore).[`modes`](./EmailDesignContractCore#modes)

***

### presentation

> `readonly` **presentation**: `object`

Defined in: [packages/email-templates/src/email-design-contract-core.ts:92](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/email-design-contract-core.ts#L92)

#### cta

> `readonly` **cta**: `object`

##### cta.fullWidth

> `readonly` **fullWidth**: `true`

##### cta.horizontalPaddingPx

> `readonly` **horizontalPaddingPx**: `number`

##### cta.minimumHeightPx

> `readonly` **minimumHeightPx**: `number`

##### cta.radiusPx

> `readonly` **radiusPx**: `number`

##### cta.uppercase

> `readonly` **uppercase**: `true`

#### footer

> `readonly` **footer**: `object`

##### footer.dividerPx

> `readonly` **dividerPx**: `number`

##### footer.fontSizePx

> `readonly` **fontSizePx**: `number`

##### footer.lineHeightPx

> `readonly` **lineHeightPx**: `number`

#### header

> `readonly` **header**: `object`

##### header.brandFontPx

> `readonly` **brandFontPx**: `number`

##### header.brandRulePx

> `readonly` **brandRulePx**: `number`

##### header.descriptorFontPx

> `readonly` **descriptorFontPx**: `number`

##### header.descriptorTrackingEm

> `readonly` **descriptorTrackingEm**: `number`

##### header.logoGapPx

> `readonly` **logoGapPx**: `number`

##### header.logoSizePx

> `readonly` **logoSizePx**: `number`

#### Inherited from

[`EmailDesignContractCore`](./EmailDesignContractCore).[`presentation`](./EmailDesignContractCore#presentation)

***

### schemaVersion

> `readonly` **schemaVersion**: `3`

Defined in: [packages/email-templates/src/email-design-contract-core.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/email-design-contract-core.ts#L40)

#### Inherited from

[`EmailDesignContractCore`](./EmailDesignContractCore).[`schemaVersion`](./EmailDesignContractCore#schemaversion)
