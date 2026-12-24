# Function: setInLocalStorage()

> **setInLocalStorage**(`key`, `value`): `void`

Defined in: [packages/helpers/src/browser/storage.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/storage.ts#L66)

**`Internal`**

Set a value in local storage. Will not throw an error if localStorage is not available.

## Parameters

### key

`string`

The key to set.

### value

`string`

The value to set.

## Returns

`void`

## Example

```ts
const preferences = { theme: 'dark', language: 'en' }
setInLocalStorage('user-preferences', JSON.stringify(preferences))
```
