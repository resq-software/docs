# Function: compareByRisk()

> **compareByRisk**(`left`, `right`): `number`

Defined in: [arpa.ts:72](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/arpa.ts#L72)

Order contacts by how much they matter: a usable CPA first and smallest first, then by
range.

Contacts with no CPA are **not assumed safe** — they are simply unranked on that axis
and fall back to proximity. Sorting them to the front would cry wolf; sorting them out
of sight would hide a contact that is not reporting motion, which is often the one
worth looking at.

## Parameters

### left

`Readonly`\<[`RankableContact`](../interfaces/RankableContact)\>

### right

`Readonly`\<[`RankableContact`](../interfaces/RankableContact)\>

## Returns

`number`
