# Interface: ConsoleAlert

Defined in: [packages/ui/src/components/alert-list/alert-list.tsx:75](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/alert-list/alert-list.tsx#L75)

A single console alert, already deduplicated by the caller's store.

## Properties

### acknowledged?

> `optional` **acknowledged?**: `boolean`

Defined in: [packages/ui/src/components/alert-list/alert-list.tsx:88](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/alert-list/alert-list.tsx#L88)

Whether an operator has acknowledged it.

***

### active?

> `optional` **active?**: `boolean`

Defined in: [packages/ui/src/components/alert-list/alert-list.tsx:86](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/alert-list/alert-list.tsx#L86)

Whether the underlying condition is still present.

***

### count?

> `optional` **count?**: `number`

Defined in: [packages/ui/src/components/alert-list/alert-list.tsx:84](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/alert-list/alert-list.tsx#L84)

How many times this alert has been reported since it first appeared.

***

### firstSeen?

> `optional` **firstSeen?**: `number`

Defined in: [packages/ui/src/components/alert-list/alert-list.tsx:90](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/alert-list/alert-list.tsx#L90)

Epoch milliseconds of first occurrence; the tiebreak for ordering.

***

### id

> **id**: `string`

Defined in: [packages/ui/src/components/alert-list/alert-list.tsx:77](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/alert-list/alert-list.tsx#L77)

Stable identity, used for dedupe and acknowledgement.

***

### message

> **message**: `string`

Defined in: [packages/ui/src/components/alert-list/alert-list.tsx:80](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/alert-list/alert-list.tsx#L80)

Operator-facing text.

***

### severity

> **severity**: [`AlertSeverity`](../type-aliases/AlertSeverity)

Defined in: [packages/ui/src/components/alert-list/alert-list.tsx:78](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/alert-list/alert-list.tsx#L78)

***

### source?

> `optional` **source?**: `string`

Defined in: [packages/ui/src/components/alert-list/alert-list.tsx:82](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/alert-list/alert-list.tsx#L82)

Where it came from, e.g. `"battery"` or a ROS node name.
