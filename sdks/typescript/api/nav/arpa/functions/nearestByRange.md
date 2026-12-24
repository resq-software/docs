# Function: nearestByRange()

> **nearestByRange**\<`T`\>(`contacts`): `T` \| `null`

Defined in: [arpa.ts:90](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/arpa.ts#L90)

The closest contact by range.

Searches the given set rather than assuming it is range-sorted, so a caller can pass
the contacts it actually drew and have the answer describe what is on screen.

## Type Parameters

### T

`T` *extends* [`RankableContact`](../interfaces/RankableContact)

## Parameters

### contacts

readonly `T`[]

## Returns

`T` \| `null`
