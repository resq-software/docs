# Function: isIOS()

> **isIOS**(): `boolean`

Defined in: [packages/helpers/src/browser/platform.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/platform.ts#L60)

Detect whether the current user agent is an iOS device (iPad, iPhone, iPod).

## Returns

`boolean`

`true` if the platform is iOS, otherwise `false`.

## See

https://developer.mozilla.org/en-US/docs/Web/API/Navigator/userAgent

## Example

```ts
if (isIOS()) console.log("Running on iOS");
```
