# Function: isValidEmail()

> **isValidEmail**(`email`): `email is Email`

Defined in: [sanitize.ts:986](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L986)

Validates if a string is a valid email address using Effect Schema.

Narrows the input to [Email](../type-aliases/Email) on success, so validated call sites
carry the brand into downstream code.

## Parameters

### email

`string`

The string to validate.

## Returns

`email is Email`

true if valid email, false otherwise.
