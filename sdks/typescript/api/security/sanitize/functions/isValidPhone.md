# Function: isValidPhone()

> **isValidPhone**(`phone`): `phone is PhoneNumber`

Defined in: [sanitize.ts:998](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L998)

Validates if a string is a valid phone number using Effect Schema.

Narrows the input to [PhoneNumber](../type-aliases/PhoneNumber) on success.

## Parameters

### phone

`string`

The string to validate.

## Returns

`phone is PhoneNumber`

true if valid phone number, false otherwise.
