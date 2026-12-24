# Interface: ScopeContact

Defined in: [packages/ui/src/components/contact-scope/contact-scope.tsx:109](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/contact-scope/contact-scope.tsx#L109)

A tracked contact, as reported by AIS or radar.

## Properties

### bearing

> **bearing**: `number`

Defined in: [packages/ui/src/components/contact-scope/contact-scope.tsx:113](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/contact-scope/contact-scope.tsx#L113)

True bearing to the contact, in degrees clockwise from north.

***

### course?

> `optional` **course?**: `number`

Defined in: [packages/ui/src/components/contact-scope/contact-scope.tsx:117](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/contact-scope/contact-scope.tsx#L117)

Contact's course over ground in degrees true.

***

### cpa?

> `optional` **cpa?**: `number`

Defined in: [packages/ui/src/components/contact-scope/contact-scope.tsx:121](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/contact-scope/contact-scope.tsx#L121)

Closest point of approach, in the same unit as `range`.

***

### id

> **id**: `string`

Defined in: [packages/ui/src/components/contact-scope/contact-scope.tsx:111](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/contact-scope/contact-scope.tsx#L111)

Stable identifier — MMSI, call sign or track number.

***

### range

> **range**: `number`

Defined in: [packages/ui/src/components/contact-scope/contact-scope.tsx:115](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/contact-scope/contact-scope.tsx#L115)

Range to the contact, in the same unit as `rangeMax`.

***

### speed?

> `optional` **speed?**: `number`

Defined in: [packages/ui/src/components/contact-scope/contact-scope.tsx:119](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/contact-scope/contact-scope.tsx#L119)

Contact's speed over ground in knots; scales its course vector.

***

### tcpa?

> `optional` **tcpa?**: `number`

Defined in: [packages/ui/src/components/contact-scope/contact-scope.tsx:123](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/contact-scope/contact-scope.tsx#L123)

Time to closest point of approach, in minutes.
