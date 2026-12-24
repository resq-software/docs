# Interface: DataTableColumnMeta

Defined in: [packages/ui/src/components/data-table/data-table-types.ts:36](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table-types.ts#L36)

Optional presentation hints read from a column's `meta`.
Unknown or malformed meta is ignored, never thrown on.

## Properties

### align?

> `optional` **align?**: `"center"` \| `"start"` \| `"end"`

Defined in: [packages/ui/src/components/data-table/data-table-types.ts:38](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table-types.ts#L38)

Alignment of header and cells. Defaults to `start`.

***

### className?

> `optional` **className?**: `string`

Defined in: [packages/ui/src/components/data-table/data-table-types.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table-types.ts#L40)

Extra classes for body cells in this column.

***

### headerClassName?

> `optional` **headerClassName?**: `string`

Defined in: [packages/ui/src/components/data-table/data-table-types.ts:42](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table-types.ts#L42)

Extra classes for the header cell.

***

### label?

> `optional` **label?**: `string`

Defined in: [packages/ui/src/components/data-table/data-table-types.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table-types.ts#L44)

Name shown in the column menu when `header` is not a plain string.

***

### rowHeader?

> `optional` **rowHeader?**: `boolean`

Defined in: [packages/ui/src/components/data-table/data-table-types.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table-types.ts#L46)

Render this column's cells as row headers (`th scope="row"`) so a row has an accessible name.
