# Function: elementSafeTagName()

> **elementSafeTagName**(`element`): `string`

Defined in: [packages/helpers/src/browser/dom-utils.ts:225](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/dom-utils.ts#L225)

The element's tag name in upper case, resilient to named form fields that
shadow `tagName` (e.g. `<input name="tagName">`).

## Parameters

### element

`Element`

## Returns

`string`
