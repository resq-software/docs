# Function: isAndroid()

> **isAndroid**(): `boolean`

Defined in: [packages/helpers/src/browser/platform.ts:73](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/platform.ts#L73)

Detect whether the current user agent is an Android device.

## Returns

`boolean`

`true` if the platform is Android, otherwise `false`.

## See

https://developer.mozilla.org/en-US/docs/Web/API/Navigator/userAgent

## Example

```ts
if (isAndroid()) console.log("Running on Android");
```
