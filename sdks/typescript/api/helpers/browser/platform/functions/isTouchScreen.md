# Function: isTouchScreen()

> **isTouchScreen**(): `boolean`

Defined in: [packages/helpers/src/browser/platform.ts:200](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/platform.ts#L200)

Detect whether the current device has touchscreen capability.

## Returns

`boolean`

`true` if a touch screen is supported, otherwise `false`.

## See

 - https://developer.mozilla.org/en-US/docs/Web/API/Navigator/maxTouchPoints
 - https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia

## Example

```ts
if (isTouchScreen()) console.log("Device supports touch.");
```
