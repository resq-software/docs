# Interface: AssetMarkerProps

Defined in: [asset-marker.tsx:40](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset-marker.tsx#L40)

## Properties

### asset

> **asset**: [`Asset`](../../asset/interfaces/Asset)

Defined in: [asset-marker.tsx:42](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset-marker.tsx#L42)

The asset to place.

***

### children?

> `optional` **children?**: `ReactNode`

Defined in: [asset-marker.tsx:50](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset-marker.tsx#L50)

Custom marker content; replaces the default heading arrow.

***

### color?

> `optional` **color?**: `string`

Defined in: [asset-marker.tsx:46](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset-marker.tsx#L46)

Fill colour of the default arrow.

***

### onSelect?

> `optional` **onSelect?**: (`asset`) =&gt; `void`

Defined in: [asset-marker.tsx:48](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset-marker.tsx#L48)

Selection handler.

#### Parameters

##### asset

[`Asset`](../../asset/interfaces/Asset)

#### Returns

`void`

***

### size?

> `optional` **size?**: `number`

Defined in: [asset-marker.tsx:44](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset-marker.tsx#L44)

Marker size in px (default 28).
