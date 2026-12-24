# Function: redactPIIEffect()

> **redactPIIEffect**(`text`, `options?`): `Exit`\<`string`, `SchemaError`\>

Defined in: [sanitize.ts:808](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L808)

Redacts PII from text using Effect Schema validated options.

Total — never throws. Failure to decode `options` is returned as a resolved
Exit.Exit failure carrying the S.SchemaError. By default
dates are **not** redacted (`redactDates` defaults to `false`); every other
category defaults to `true`.

## Parameters

### text

`string`

The text to redact PII from.

### options?

Configuration options for redaction.

#### redactCreditCards?

`boolean` = `...`

#### redactDates?

`boolean` = `...`

#### redactEmails?

`boolean` = `...`

#### redactIPs?

`boolean` = `...`

#### redactPhones?

`boolean` = `...`

#### redactSSN?

`boolean` = `...`

## Returns

`Exit`\<`string`, `SchemaError`\>

An Exit.Exit: success carries the redacted text, failure
  carries a S.SchemaError from invalid `options`.
