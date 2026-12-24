# Function: isChromeOS()

> **isChromeOS**(): `boolean`

Defined in: [packages/helpers/src/browser/platform.ts:111](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/platform.ts#L111)

Detect whether the current user agent is Chrome OS.

## Returns

`boolean`

`true` if the platform is Chrome OS, otherwise `false`.

## See

https://developer.mozilla.org/en-US/docs/Web/API/Navigator/userAgent

## Example

```ts
if (isChromeOS()) console.log("Running on Chrome OS");
```
