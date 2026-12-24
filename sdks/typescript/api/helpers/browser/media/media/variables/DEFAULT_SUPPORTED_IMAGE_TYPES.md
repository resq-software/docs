# Variable: DEFAULT\_SUPPORTED\_IMAGE\_TYPES

> `const` **DEFAULT\_SUPPORTED\_IMAGE\_TYPES**: readonly (`"image/svg+xml"` \| `"image/jpeg"` \| `"image/png"` \| `"image/webp"` \| `"image/gif"` \| `"image/apng"` \| `"image/avif"`)[]

Defined in: [packages/helpers/src/browser/media/media.ts:96](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/media/media.ts#L96)

Array of all supported image MIME types, combining static, vector, and animated types.

## Example

```ts
import { DEFAULT_SUPPORTED_IMAGE_TYPES } from '@resq-systems/helpers/browser'

const isSupported = DEFAULT_SUPPORTED_IMAGE_TYPES.includes('image/png')
console.log(isSupported) // true
```
