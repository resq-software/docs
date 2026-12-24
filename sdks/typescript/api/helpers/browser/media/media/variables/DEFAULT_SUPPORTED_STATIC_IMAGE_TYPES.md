# Variable: DEFAULT\_SUPPORTED\_STATIC\_IMAGE\_TYPES

> `const` **DEFAULT\_SUPPORTED\_STATIC\_IMAGE\_TYPES**: readonly (`"image/jpeg"` \| `"image/png"` \| `"image/webp"`)[]

Defined in: [packages/helpers/src/browser/media/media.ts:62](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/media/media.ts#L62)

Array of supported static (non-animated) image MIME types.

## Example

```ts
import { DEFAULT_SUPPORTED_STATIC_IMAGE_TYPES } from '@resq-systems/helpers/browser'

const isStatic = DEFAULT_SUPPORTED_STATIC_IMAGE_TYPES.includes('image/jpeg')
console.log(isStatic) // true
```
