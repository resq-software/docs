# Function: getPlatform()

> **getPlatform**(): [`Platform`](../type-aliases/Platform)

Defined in: [packages/helpers/src/browser/platform.ts:170](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/platform.ts#L170)

Resolve the device platform: `"ios"`, `"android"`, `"macos"`, `"chromeos"`,
`"windows"`, or `"unknown"`.

## Returns

[`Platform`](../type-aliases/Platform)

The detected platform.

## See

 - [isIOS](./isIOS)
 - [isAndroid](./isAndroid)
 - [isMacOS](./isMacOS)
 - [isChromeOS](./isChromeOS)
 - [isWindows](./isWindows)

## Example

```ts
const platform = getPlatform(); // → "android", "ios", etc.
```
