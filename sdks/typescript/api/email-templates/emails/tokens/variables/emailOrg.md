# Variable: emailOrg

> `const` **emailOrg**: `object`

Defined in: [packages/email-templates/src/emails/tokens.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/tokens.ts#L57)

Organization identity for email chrome (header lockup, signatures, legal
footer), derived from the shared `@resq-systems/constants` brand so names,
addresses, and legal URLs live in one place across apps.

## Type Declaration

### brandName

> `readonly` **brandName**: `string` = `brand.name`

### descriptor

> `readonly` **descriptor**: `string` = `brand.emailDescriptor`

### legalName

> `readonly` **legalName**: `string` = `brand.legalName`

### logoUrl

> `readonly` **logoUrl**: `string` = `emailDesignContract.identity.logoUrl`

### privacyUrl

> `readonly` **privacyUrl**: `string` = `brand.legal.privacyUrl`

### productName

> `readonly` **productName**: `string` = `brand.productName`

### registeredAddress

> `readonly` **registeredAddress**: `string` = `brand.postalAddress`

### supportEmail

> `readonly` **supportEmail**: `string` = `brand.email.support`

### termsUrl

> `readonly` **termsUrl**: `string` = `brand.legal.termsUrl`

### websiteUrl

> `readonly` **websiteUrl**: `string` = `brand.domains.marketing`
