# Function: setInSessionStorage()

> **setInSessionStorage**(`key`, `value`): `void`

Defined in: [packages/helpers/src/browser/storage.ts:149](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/storage.ts#L149)

**`Internal`**

Set a value in session storage. Will not throw an error if sessionStorage is not available.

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
setInSessionStorage('current-tool', 'select')
setInSessionStorage('temp-data', JSON.stringify({ x: 100, y: 200 }))
```
