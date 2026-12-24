# Function: createCoalescer()

> **createCoalescer**\<`T`\>(`options`): [`Coalescer`](../interfaces/Coalescer)

Defined in: [coalesce.ts:135](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L135)

Create a coalescer.

## Type Parameters

### T

`T`

## Parameters

### options

`Readonly`\<[`CoalescerOptions`](../interfaces/CoalescerOptions)\<`T`\>\>

## Returns

[`Coalescer`](../interfaces/Coalescer)

## Examples

**Latest-wins attitude at render rate**

```ts
const attitude = createCoalescer({
  select: (raw) => parseAttitude(raw),
  onFlush: ({ value }) => setAttitude(value),
});
```

**Accumulate every sample for a chart**

```ts
const series = createCoalescer({
  select: (raw) => [Number(raw)],
  reduce: (previous, next) => [...(previous ?? []), ...next].slice(-600),
  onFlush: ({ value }) => setSeries(value),
});
```
