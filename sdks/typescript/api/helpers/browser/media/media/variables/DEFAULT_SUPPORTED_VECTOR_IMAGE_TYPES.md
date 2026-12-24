# Variable: DEFAULT\_SUPPORTED\_VECTOR\_IMAGE\_TYPES

> `const` **DEFAULT\_SUPPORTED\_VECTOR\_IMAGE\_TYPES**: readonly `"image/svg+xml"`[]

Defined in: [packages/helpers/src/browser/media/media.ts:49](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/media/media.ts#L49)

Array of supported vector image MIME types.

## Example

```ts
import { DEFAULT_SUPPORTED_VECTOR_IMAGE_TYPES } from '@resq-systems/helpers/browser'

const isSvg = DEFAULT_SUPPORTED_VECTOR_IMAGE_TYPES.includes('image/svg+xml')
console.log(isSvg) // true
```
