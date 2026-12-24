# Variable: registry

> `const` **registry**: `Record`\<`"otp"` \| `"welcome"` \| `"password-reset"` \| `"notification"` \| `"incident-alert"` \| `"password-changed"` \| `"new-device-login"` \| `"mission-approval"` \| `"org-invitation"`, [`EmailRegistryEntry`](../../mailer/interfaces/EmailRegistryEntry)\> = `resqMailer.registry`

Defined in: [packages/email-templates/src/registry.tsx:31](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/registry.tsx#L31)

Maps each built-in template `name` to its `{ subject, render }`. Derived from
the default mailer, so it always matches the contract.
