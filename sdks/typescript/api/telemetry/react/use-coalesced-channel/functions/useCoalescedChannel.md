# Function: useCoalescedChannel()

> **useCoalescedChannel**\<`T`\>(`options`): [`CoalescedChannel`](../interfaces/CoalescedChannel)\<`T`\>

Defined in: [react/use-coalesced-channel.ts:87](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/use-coalesced-channel.ts#L87)

Subscribe to the shared socket, folding frames to one render per tick.

The returned `value` stays at its last reading when the link drops — going
blank would claim the vehicle reported nothing, which is a different fact.
Deciding that a reading has gone stale belongs to the timestamp layer, not
here.

## Type Parameters

### T

`T`

## Parameters

### options

`Readonly`\<[`CoalescedChannelOptions`](../interfaces/CoalescedChannelOptions)\<`T`\>\>

## Returns

[`CoalescedChannel`](../interfaces/CoalescedChannel)\<`T`\>

## Example

```tsx
const attitude = useCoalescedChannel({
  select: (raw) => parseAttitude(raw),
});

return <AttitudeIndicator {...attitude.value} stale={!attitude.connected} />;
```
