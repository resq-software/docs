# Variable: DEFAULT\_SUPPORT\_VIDEO\_TYPES

> `const` **DEFAULT\_SUPPORT\_VIDEO\_TYPES**: readonly (`"video/mp4"` \| `"video/webm"` \| `"video/quicktime"`)[]

Defined in: [packages/helpers/src/browser/media/media.ts:113](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/media/media.ts#L113)

Array of supported video MIME types.

## Example

```ts
import { DEFAULT_SUPPORT_VIDEO_TYPES } from '@resq-systems/helpers/browser'

const isVideo = DEFAULT_SUPPORT_VIDEO_TYPES.includes('video/mp4')
console.log(isVideo) // true
```
