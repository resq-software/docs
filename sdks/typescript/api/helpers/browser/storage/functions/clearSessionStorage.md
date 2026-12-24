# Function: clearSessionStorage()

> **clearSessionStorage**(): `void`

Defined in: [packages/helpers/src/browser/storage.ts:186](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/storage.ts#L186)

**`Internal`**

Clear all values from session storage. Will not throw an error if sessionStorage is not available.

## Returns

`void`

## Example

```ts
clearSessionStorage()
// All sessionStorage data is now cleared
```
