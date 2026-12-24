# Function: deleteFromSessionStorage()

> **deleteFromSessionStorage**(`key`): `void`

Defined in: [packages/helpers/src/browser/storage.ts:168](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/storage.ts#L168)

**`Internal`**

Remove a value from session storage. Will not throw an error if sessionStorage is not available.

## Parameters

### key

`string`

The key to remove.

## Returns

`void`

## Example

```ts
deleteFromSessionStorage('temp-data')
// Value is now removed from sessionStorage
```
