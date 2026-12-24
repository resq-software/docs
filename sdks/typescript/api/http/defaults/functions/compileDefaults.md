# Function: compileDefaults()

> **compileDefaults**(`defaults`): [`ClientDefaults`](../interfaces/ClientDefaults)

Defined in: [packages/http/src/defaults.ts:397](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/defaults.ts#L397)

**`Internal`**

Checks a client's defaults and copies them, so nothing done to the object
later changes the client. Each option is read once; a getter that throws
propagates.

## Parameters

### defaults

`unknown`

## Returns

[`ClientDefaults`](../interfaces/ClientDefaults)

## Throws

TypeError - When the defaults are not an options object, or hold an
  option a client cannot default, one that does not exist or an invalid value.
  The message names the option and never quotes a header value.
