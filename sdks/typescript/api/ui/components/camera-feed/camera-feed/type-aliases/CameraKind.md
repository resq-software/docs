# Type Alias: CameraKind

> **CameraKind** = `"stream"` \| `"video"` \| `"mjpeg"`

Defined in: [packages/ui/src/components/camera-feed/camera-feed.tsx:55](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/camera-feed/camera-feed.tsx#L55)

How the picture is delivered. `stream` means the shell attaches a
`MediaStream` through `videoRef`; `mjpeg` is a plain `<img>`; `video` is a
`<video>` with a `src`.
