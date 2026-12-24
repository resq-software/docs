# Function: deleteFromLocalStorage()

> **deleteFromLocalStorage**(`key`): `void`

Defined in: [packages/helpers/src/browser/storage.ts:85](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/storage.ts#L85)

**`Internal`**

Remove a value from local storage. Will not throw an error if localStorage is not available.

## Parameters

### key

`string`

The key to remove.

## Returns

`void`

## Example

```ts
deleteFromLocalStorage('user-preferences')
// Value is now removed from localStorage
```
