# Function: aisToContact()

> **aisToContact**(`report`, `own`): [`ScopeContact`](../../../components/contact-scope/contact-scope/interfaces/ScopeContact) \| `null`

Defined in: [packages/ui/src/adapters/ais.ts:146](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ais.ts#L146)

AIS position report → [ScopeContact](../../../components/contact-scope/contact-scope/interfaces/ScopeContact), relative to own vessel. Returns
`null` when either position is unusable.

## Parameters

### report

`Readonly`\<[`AisPositionReport`](../interfaces/AisPositionReport)\>

### own

`Readonly`\<[`OwnShip`](../interfaces/OwnShip)\>

## Returns

[`ScopeContact`](../../../components/contact-scope/contact-scope/interfaces/ScopeContact) \| `null`

## Example

```tsx
<ContactScope contacts={aisToContacts(reports, ownShip)} heading={ownShip.course} />
```
