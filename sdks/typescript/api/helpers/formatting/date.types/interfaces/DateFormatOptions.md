# Interface: DateFormatOptions

Defined in: [packages/helpers/src/formatting/date.types.ts:35](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/formatting/date.types.ts#L35)

Format options for date display — the subset of `Intl.DateTimeFormat`
component options the formatters expose.

Every field is optional and passed straight through to `Intl`: only the
components you set appear in the output, and the set of present fields
determines the shape of the result (e.g. `month` + `year` yields `"Jan 2023"`,
adding `hour` + `minute` yields a date-time). The token values match `Intl`'s
own vocabulary.

## Properties

### day?

> `optional` **day?**: `"numeric"` \| `"2-digit"`

Defined in: [packages/helpers/src/formatting/date.types.ts:41](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/formatting/date.types.ts#L41)

`"numeric"` → `5`, `"2-digit"` → `05`.

***

### hour?

> `optional` **hour?**: `"numeric"` \| `"2-digit"`

Defined in: [packages/helpers/src/formatting/date.types.ts:43](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/formatting/date.types.ts#L43)

Hour digits; rendered in the formatter's fixed UTC zone.

***

### minute?

> `optional` **minute?**: `"numeric"` \| `"2-digit"`

Defined in: [packages/helpers/src/formatting/date.types.ts:45](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/formatting/date.types.ts#L45)

Minute digits, e.g. `"2-digit"` → `07`.

***

### month?

> `optional` **month?**: `"short"` \| `"long"` \| `"numeric"`

Defined in: [packages/helpers/src/formatting/date.types.ts:37](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/formatting/date.types.ts#L37)

`"short"` → `Jan`, `"long"` → `January`, `"numeric"` → `1`.

***

### year?

> `optional` **year?**: `"numeric"` \| `"2-digit"`

Defined in: [packages/helpers/src/formatting/date.types.ts:39](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/formatting/date.types.ts#L39)

`"numeric"` → `2023`, `"2-digit"` → `23`.
