# Function: AlertList()

> **AlertList**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/alert-list/alert-list.tsx:166](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/alert-list/alert-list.tsx#L166)

Ranked, acknowledgeable fault list.

## Parameters

### \_\_namedParameters

`Readonly`\<[`AlertListProps`](../interfaces/AlertListProps)\>

## Returns

`Element`

## Example

```tsx
<AlertList alerts={alerts} onAcknowledge={ack} maxVisible={8} />
```
