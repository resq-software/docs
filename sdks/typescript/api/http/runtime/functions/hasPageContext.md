# Function: hasPageContext()

> **hasPageContext**(): `boolean`

Defined in: [packages/http/src/runtime.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/runtime.ts#L40)

**`Internal`**

Whether the code runs in a browser page or a worker. There a manual redirect
comes back opaque (status `0`, no `Location`), so it can be refused but not
followed.

## Returns

`boolean`
