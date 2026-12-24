# Function: formatBearing()

> **formatBearing**(`value`): `string`

Defined in: [arpa.ts:118](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/arpa.ts#L118)

Three-digit marine bearing, so 7° reads as `007`.

The leading zeros are not decoration: a three-digit group is how a bearing is spoken
and written at sea, and it keeps a column of bearings aligned.

## Parameters

### value

`number`

## Returns

`string`
