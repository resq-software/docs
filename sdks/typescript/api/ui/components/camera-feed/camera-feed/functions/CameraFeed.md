# Function: CameraFeed()

> **CameraFeed**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/camera-feed/camera-feed.tsx:157](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/camera-feed/camera-feed.tsx#L157)

A camera rectangle and its states.

## Parameters

### \_\_namedParameters

`Readonly`\<[`CameraFeedProps`](../interfaces/CameraFeedProps)\>

## Returns

`Element`

## Examples

**WebRTC, attached by the shell**

```tsx
<CameraFeed name="Bow" status="live" videoRef={ref} />
```

**An MJPEG endpoint**

```tsx
<CameraFeed kind="mjpeg" name="Payload" src={url} />
```
