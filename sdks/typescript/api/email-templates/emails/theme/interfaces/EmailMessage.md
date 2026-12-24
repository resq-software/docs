# Interface: EmailMessage

Defined in: [packages/email-templates/src/emails/theme.tsx:290](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L290)

Per-send message policy carried through context to the legal footer.

Legal controls render only for `"marketing"` messages. The mailer boundary
requires [EmailMessage.unsubscribeUrl](#unsubscribeurl); preference management remains a
separate optional destination. Neither URL ever falls back to the homepage.

## Properties

### category

> **category**: `"transactional"` \| `"marketing"`

Defined in: [packages/email-templates/src/emails/theme.tsx:292](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L292)

Compliance class; defaults to `transactional`.

***

### preferencesUrl?

> `optional` **preferencesUrl?**: `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:296](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L296)

Separate optional preference-management URL for marketing sends.

***

### unsubscribeUrl?

> `optional` **unsubscribeUrl?**: `string`

Defined in: [packages/email-templates/src/emails/theme.tsx:294](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L294)

Absolute unsubscribe URL; required by the mailer boundary for marketing sends.
