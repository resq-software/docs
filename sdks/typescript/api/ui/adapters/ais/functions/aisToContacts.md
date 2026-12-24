# Function: aisToContacts()

> **aisToContacts**(`reports`, `own`): [`ScopeContact`](../../../components/contact-scope/contact-scope/interfaces/ScopeContact)[]

Defined in: [packages/ui/src/adapters/ais.ts:176](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ais.ts#L176)

Map a batch of reports, dropping any that cannot be plotted. Order is
preserved; `ContactScope` sorts by range itself.

## Parameters

### reports

readonly [`AisPositionReport`](../interfaces/AisPositionReport)[]

### own

`Readonly`\<[`OwnShip`](../interfaces/OwnShip)\>

## Returns

[`ScopeContact`](../../../components/contact-scope/contact-scope/interfaces/ScopeContact)[]
