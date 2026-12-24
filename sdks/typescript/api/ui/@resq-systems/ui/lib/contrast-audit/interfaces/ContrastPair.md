# Interface: ContrastPair

Defined in: [packages/ui/src/lib/contrast-audit.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L40)

Specification for one contrast check: foreground token, background
token, required WCAG ratio, and a category label for reports.

## Properties

### bg

> **bg**: `string`

Defined in: [packages/ui/src/lib/contrast-audit.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L44)

Background token name.

***

### fg

> **fg**: `string`

Defined in: [packages/ui/src/lib/contrast-audit.ts:42](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L42)

Foreground token name.

***

### label

> **label**: `string`

Defined in: [packages/ui/src/lib/contrast-audit.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L48)

Free-form category label (`"text"`, `"UI"`, `"large"`, …).

***

### minRatio

> **minRatio**: `number`

Defined in: [packages/ui/src/lib/contrast-audit.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L46)

Minimum ratio required (4.5 for normal text, 3 for UI / large text).
