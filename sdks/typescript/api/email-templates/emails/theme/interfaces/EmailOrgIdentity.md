# Interface: EmailOrgIdentity

Defined in: [packages/email-templates/src/emails/theme.tsx:55](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L55)

Organization identity rendered into email chrome (header, signature, footer).

All `*Url` fields are absolute URLs. [EmailOrgIdentity.registeredAddress](#registeredaddress)
leads with the legal entity name, so it stands alone as a complete CAN-SPAM
postal line without a separate `legalName` line in the footer.

## Properties

### brandName

> **brandName**: `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:57](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L57)

Short brand name used in sign-offs, e.g. "— The &#123;brandName&#125; team".

***

### descriptor

> **descriptor**: `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:61](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L61)

Descriptor shown beneath the company name in the header lockup.

***

### legalName

> **legalName**: `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:63](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L63)

Full legal entity name.

***

### logoUrl

> **logoUrl**: `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:80](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L80)

Absolute URL of the header logo image. Its default mirrors the versioned
email design contract, but Email.Header deliberately renders the
integrity-pinned contract URL, so overriding this value does not change the
built-in header lockup.

***

### privacyUrl

> **privacyUrl**: `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:73](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L73)

Absolute URL of the Privacy page.

***

### productName

> **productName**: `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:59](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L59)

Product name shown in the header lockup beside the logo.

***

### registeredAddress

> **registeredAddress**: `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:65](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L65)

Registered postal address, prefixed with the legal name; a complete CAN-SPAM line.

***

### supportEmail

> **supportEmail**: `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:67](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L67)

Support inbox address, rendered as a `mailto:` link.

***

### termsUrl

> **termsUrl**: `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:71](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L71)

Absolute URL of the Terms page.

***

### websiteUrl

> **websiteUrl**: `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:69](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L69)

Marketing/website URL (absolute). Never used as an unsubscribe target.
