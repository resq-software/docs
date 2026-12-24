# Interface: DataTableProps\<TData\>

Defined in: [packages/ui/src/components/data-table/data-table.tsx:85](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L85)

Props for [DataTable](../functions/DataTable).

Sorting, column visibility, density, expansion and row selection are each
controlled when you pass the value (`sorting`, `columnVisibility`, ...) and
uncontrolled otherwise. When controlled, each `on*Change` receives the next
value, resolved against the value you last passed in:
- changes requested within one event build on each other;
- if you do not pass a requested value back (you rejected it), the next event
  starts again from your value;
- if you commit asynchronously (URL state, a transition, a debounce), a change
  requested before that commit also starts from your last committed value, so
  the earlier request is superseded. Commit synchronously, or merge requests
  yourself, if every intermediate change must survive.

## Type Parameters

### TData

`TData`

## Properties

### className?

> `optional` **className?**: `string`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:94](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L94)

***

### columns

> **columns**: readonly [`DataTableColumn`](../../data-table-types/type-aliases/DataTableColumn)\<`TData`\>[]

Defined in: [packages/ui/src/components/data-table/data-table.tsx:91](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L91)

TanStack Table v8 column definitions. Use `meta` for alignment and labels.

***

### columnVisibility?

> `optional` **columnVisibility?**: [`DataTableFlags`](../../data-table-types/type-aliases/DataTableFlags)

Defined in: [packages/ui/src/components/data-table/data-table.tsx:111](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L111)

Column visibility keyed by column id; absent = visible (controlled).

***

### data

> **data**: readonly `TData`[]

Defined in: [packages/ui/src/components/data-table/data-table.tsx:89](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L89)

Rows to show. The array is never mutated.

***

### defaultDensity?

> `optional` **defaultDensity?**: [`DataTableDensity`](../../data-table-types/type-aliases/DataTableDensity)

Defined in: [packages/ui/src/components/data-table/data-table.tsx:118](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L118)

***

### defaultSorting?

> `optional` **defaultSorting?**: [`SortingState`](../../type-aliases/SortingState)

Defined in: [packages/ui/src/components/data-table/data-table.tsx:105](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L105)

***

### density?

> `optional` **density?**: [`DataTableDensity`](../../data-table-types/type-aliases/DataTableDensity)

Defined in: [packages/ui/src/components/data-table/data-table.tsx:117](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L117)

Row density (controlled).

***

### emptyState?

> `optional` **emptyState?**: `ReactNode`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:143](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L143)

Shown in place of rows when `data` is empty and not loading.

***

### enableRowSelection?

> `optional` **enableRowSelection?**: `boolean`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:130](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L130)

Add a leading checkbox column.

***

### expanded?

> `optional` **expanded?**: [`DataTableFlags`](../../data-table-types/type-aliases/DataTableFlags)

Defined in: [packages/ui/src/components/data-table/data-table.tsx:126](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L126)

Expanded row ids (controlled).

***

### footer?

> `optional` **footer?**: `ReactNode`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:150](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L150)

Rendered under the scroll area (pagination, counts, caveats).

***

### getRowId?

> `optional` **getRowId?**: (`row`, `index`) =&gt; `string`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:93](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L93)

Stable id for a row; defaults to its index. Needed to persist expansion/selection.

#### Parameters

##### row

`TData`

##### index

`number`

#### Returns

`string`

***

### label

> **label**: `string`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:87](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L87)

Accessible name of the table (rendered as `aria-label`).

***

### loading?

> `optional` **loading?**: `boolean`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:140](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L140)

Show skeleton rows while there is nothing to display yet.

***

### loadingRows?

> `optional` **loadingRows?**: `number`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:141](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L141)

***

### manualSorting?

> `optional` **manualSorting?**: `boolean`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:108](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L108)

Report sorting intent only; the host sorts `data`.

***

### onColumnVisibilityChange?

> `optional` **onColumnVisibilityChange?**: (`next`) =&gt; `void`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:112](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L112)

#### Parameters

##### next

[`DataTableFlags`](../../data-table-types/type-aliases/DataTableFlags)

#### Returns

`void`

***

### onDensityChange?

> `optional` **onDensityChange?**: (`next`) =&gt; `void`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:119](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L119)

#### Parameters

##### next

[`DataTableDensity`](../../data-table-types/type-aliases/DataTableDensity)

#### Returns

`void`

***

### onExpandedChange?

> `optional` **onExpandedChange?**: (`next`) =&gt; `void`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:127](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L127)

#### Parameters

##### next

[`DataTableFlags`](../../data-table-types/type-aliases/DataTableFlags)

#### Returns

`void`

***

### onRowActivate?

> `optional` **onRowActivate?**: (`row`) =&gt; `void`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:135](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L135)

Enter on a row (when it is not expandable) calls this.

#### Parameters

##### row

`TData`

#### Returns

`void`

***

### onRowSelectionChange?

> `optional` **onRowSelectionChange?**: (`next`) =&gt; `void`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:132](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L132)

#### Parameters

##### next

[`DataTableFlags`](../../data-table-types/type-aliases/DataTableFlags)

#### Returns

`void`

***

### onSortingChange?

> `optional` **onSortingChange?**: (`next`) =&gt; `void`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:106](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L106)

#### Parameters

##### next

[`SortingState`](../../type-aliases/SortingState)

#### Returns

`void`

***

### renderDetail?

> `optional` **renderDetail?**: (`row`) =&gt; `ReactNode`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:124](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L124)

Render a detail panel for a row; its presence makes rows expandable.

#### Parameters

##### row

`TData`

#### Returns

`ReactNode`

***

### rowClassName?

> `optional` **rowClassName?**: (`row`) =&gt; `string` \| `undefined`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:137](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L137)

Extra classes for one row, e.g. to flag a state.

#### Parameters

##### row

`TData`

#### Returns

`string` \| `undefined`

***

### rowSelection?

> `optional` **rowSelection?**: [`DataTableFlags`](../../data-table-types/type-aliases/DataTableFlags)

Defined in: [packages/ui/src/components/data-table/data-table.tsx:131](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L131)

***

### scrollClassName?

> `optional` **scrollClassName?**: `string`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:99](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L99)

Classes for the scroll area, e.g. `max-h-96`. The sticky header engages once
the scroll area has a bounded height (this, or a height-constrained parent).

***

### showColumnMenu?

> `optional` **showColumnMenu?**: `boolean`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:114](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L114)

Show the "Columns" menu. Default `true`.

***

### showDensityToggle?

> `optional` **showDensityToggle?**: `boolean`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:121](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L121)

Show the density toggle. Default `true`.

***

### sorting?

> `optional` **sorting?**: [`SortingState`](../../type-aliases/SortingState)

Defined in: [packages/ui/src/components/data-table/data-table.tsx:104](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L104)

Sorting (controlled).

***

### stickyHeader?

> `optional` **stickyHeader?**: `boolean`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:101](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L101)

Keep the header visible while the body scrolls. Default `true`.

***

### toolbar?

> `optional` **toolbar?**: `ReactNode`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:146](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L146)

Left side of the toolbar (filters, search, export).

***

### toolbarEnd?

> `optional` **toolbarEnd?**: `ReactNode`

Defined in: [packages/ui/src/components/data-table/data-table.tsx:148](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/data-table.tsx#L148)

Right side of the toolbar, before the built-in controls.
