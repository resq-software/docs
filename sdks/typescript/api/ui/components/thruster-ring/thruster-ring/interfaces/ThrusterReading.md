# Interface: ThrusterReading

Defined in: [packages/ui/src/components/thruster-ring/thruster-ring.tsx:97](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/thruster-ring/thruster-ring.tsx#L97)

A single thruster's commanded or measured output.

## Properties

### angle?

> `optional` **angle?**: `number`

Defined in: [packages/ui/src/components/thruster-ring/thruster-ring.tsx:103](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/thruster-ring/thruster-ring.tsx#L103)

Mounting bearing in degrees clockwise from the bow. Auto-spaced when omitted.

***

### label

> **label**: `string`

Defined in: [packages/ui/src/components/thruster-ring/thruster-ring.tsx:99](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/thruster-ring/thruster-ring.tsx#L99)

Short identifier, e.g. `"VR"`, `"HL"`, `"T1"`.

***

### output

> **output**: `number`

Defined in: [packages/ui/src/components/thruster-ring/thruster-ring.tsx:101](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/thruster-ring/thruster-ring.tsx#L101)

Normalized output in −1 (full reverse) … +1 (full forward).
