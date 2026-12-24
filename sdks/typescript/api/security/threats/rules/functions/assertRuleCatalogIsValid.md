# Function: assertRuleCatalogIsValid()

> **assertRuleCatalogIsValid**(`rules?`): `void`

Defined in: [threats/rules/index.ts:117](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/rules/index.ts#L117)

Assert the catalog's structural invariants.

Runs once at module load and throws on violation — see the file overview for why
these are fatal rather than warnings.

## Parameters

### rules?

readonly [`ThreatRule`](../../types/interfaces/ThreatRule)[] = `THREAT_RULES`

Catalog to validate. Defaults to [THREAT\_RULES](../variables/THREAT_RULES).

## Returns

`void`

## Throws

If any rule has a duplicate ID, an empty context list, or a
  stateful (`g`/`y`) pattern. The message lists every problem found, not just the
  first.
