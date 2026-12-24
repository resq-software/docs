# Function: isWindows()

> **isWindows**(): `boolean`

Defined in: [packages/helpers/src/browser/platform.ts:98](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/platform.ts#L98)

Detect whether the current user agent is a Windows device.

## Returns

`boolean`

`true` if the platform is Windows, otherwise `false`.

## See

https://developer.mozilla.org/en-US/docs/Web/API/Navigator/userAgent

## Example

```ts
if (isWindows()) console.log("Running on Windows");
```
