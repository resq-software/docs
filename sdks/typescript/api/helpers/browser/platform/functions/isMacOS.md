# Function: isMacOS()

> **isMacOS**(): `boolean`

Defined in: [packages/helpers/src/browser/platform.ts:85](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/platform.ts#L85)

Detect whether the current user agent is a macOS device.

## Returns

`boolean`

`true` if the platform is macOS, otherwise `false`.

## See

https://developer.mozilla.org/en-US/docs/Web/API/Navigator/userAgent

## Example

```ts
if (isMacOS()) console.log("Running on macOS");
```
