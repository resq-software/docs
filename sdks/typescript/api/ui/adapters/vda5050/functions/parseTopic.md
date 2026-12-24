# Function: parseTopic()

> **parseTopic**(`topic`): [`Vda5050TopicParts`](../interfaces/Vda5050TopicParts) \| `null`

Defined in: [packages/ui/src/adapters/vda5050.ts:139](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/vda5050.ts#L139)

Split a VDA5050 topic into its addressing parts, or `null` when it is not
well-formed.

## Parameters

### topic

`string`

## Returns

[`Vda5050TopicParts`](../interfaces/Vda5050TopicParts) \| `null`

## Example

```ts
parseTopic("uagv/v2/resq/AGV-7/state");
// → { interfaceName: "uagv", majorVersion: 2, manufacturer: "resq",
//     serialNumber: "AGV-7", topic: "state" }
```
