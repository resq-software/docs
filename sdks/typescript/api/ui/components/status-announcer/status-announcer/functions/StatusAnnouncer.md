# Function: StatusAnnouncer()

> **StatusAnnouncer**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/status-announcer/status-announcer.tsx:72](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/status-announcer/status-announcer.tsx#L72)

The console's one live region.

## Parameters

### \_\_namedParameters

`Readonly`\<[`StatusAnnouncerProps`](../interfaces/StatusAnnouncerProps)\>

## Returns

`Element`

## Example

```tsx
<StatusAnnouncer message={announcement} urgency={isCritical ? "assertive" : "polite"} />
```
