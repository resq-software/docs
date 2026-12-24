# Function: identify()

> **identify**(`userId`, `traits?`): `void`

Defined in: [index.ts:972](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L972)

Bind an identity on the shared [analytics](../variables/analytics) singleton. Convenience
wrapper over [Analytics.identify](../classes/Analytics#identify).

## Parameters

### userId

`string`

The stable user identifier.

### traits?

`Record`\<`string`, `unknown`\>

Optional user properties / person profile fields.

## Returns

`void`
