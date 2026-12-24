# Function: isWebpAnimated()

> **isWebpAnimated**(`buffer`): `boolean`

Defined in: [packages/helpers/src/browser/media/webp.ts:69](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/media/webp.ts#L69)

Determines whether a WebP image file contains animation data by checking the animation flag in the WebP VP8X chunk.

## Parameters

### buffer

`ArrayBuffer`

The ArrayBuffer containing the WebP image data

## Returns

`boolean`

True if the WebP image is animated, false otherwise

## Example

```ts
// Check if a WebP file from user input is animated
const file = new File([...], 'image.webp', { type: 'image/webp' })
const buffer = await file.arrayBuffer()
const animated = isWebpAnimated(buffer)
console.log(animated ? 'Animated WebP' : 'Static WebP')
```
