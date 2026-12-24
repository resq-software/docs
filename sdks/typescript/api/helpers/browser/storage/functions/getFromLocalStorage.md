# Function: getFromLocalStorage()

> **getFromLocalStorage**(`key`): `string` \| `null`

Defined in: [packages/helpers/src/browser/storage.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/storage.ts#L46)

**`Internal`**

Get a value from local storage.

## Parameters

### key

`string`

The key to get.

## Returns

`string` \| `null`

The stored value as a string, or null if not found or storage is unavailable.

## Example

```ts
const userTheme = getFromLocalStorage('user-theme')
if (userTheme) {
  console.log('Stored theme:', userTheme)
}
```
