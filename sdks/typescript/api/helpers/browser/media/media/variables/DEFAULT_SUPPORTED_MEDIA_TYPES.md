# Variable: DEFAULT\_SUPPORTED\_MEDIA\_TYPES

> `const` **DEFAULT\_SUPPORTED\_MEDIA\_TYPES**: readonly (`"image/svg+xml"` \| `"image/jpeg"` \| `"image/png"` \| `"image/webp"` \| `"image/gif"` \| `"image/apng"` \| `"image/avif"` \| `"video/mp4"` \| `"video/webm"` \| `"video/quicktime"`)[]

Defined in: [packages/helpers/src/browser/media/media.ts:130](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/media/media.ts#L130)

Array of all supported media MIME types, combining images and videos.

## Example

```ts
import { DEFAULT_SUPPORTED_MEDIA_TYPES } from '@resq-systems/helpers/browser'

const isMediaFile = DEFAULT_SUPPORTED_MEDIA_TYPES.includes('video/mp4')
console.log(isMediaFile) // true
```
