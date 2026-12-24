# Variable: DEFAULT\_SUPPORTED\_ANIMATED\_IMAGE\_TYPES

> `const` **DEFAULT\_SUPPORTED\_ANIMATED\_IMAGE\_TYPES**: readonly (`"image/gif"` \| `"image/apng"` \| `"image/avif"`)[]

Defined in: [packages/helpers/src/browser/media/media.ts:79](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/media/media.ts#L79)

Array of supported animated image MIME types.

## Example

```ts
import { DEFAULT_SUPPORTED_ANIMATED_IMAGE_TYPES } from '@resq-systems/helpers/browser'

const isAnimated = DEFAULT_SUPPORTED_ANIMATED_IMAGE_TYPES.includes('image/gif')
console.log(isAnimated) // true
```
