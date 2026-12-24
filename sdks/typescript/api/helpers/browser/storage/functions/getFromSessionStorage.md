# Function: getFromSessionStorage()

> **getFromSessionStorage**(`key`): `string` \| `null`

Defined in: [packages/helpers/src/browser/storage.ts:129](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/storage.ts#L129)

**`Internal`**

Get a value from session storage.

## Parameters

### key

`string`

The key to get.

## Returns

`string` \| `null`

The stored value as a string, or null if not found or storage is unavailable.

## Example

```ts
const currentTool = getFromSessionStorage('current-tool')
if (currentTool) {
  console.log('Active tool:', currentTool)
}
```
