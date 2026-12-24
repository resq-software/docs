# Type Alias: QueryParams

> **QueryParams** = `Schema.Schema.Type`\<*typeof* `QueryParams`\>

Defined in: [packages/http/src/types.ts:1058](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L1058)

Query parameters as a flat string-keyed map. Each value is a scalar
(`string | number | boolean`), `null`/`undefined`, or an array of scalars.

Serialisation invariants (buildQueryString): `null`/`undefined` values
— and `null`/`undefined` array elements — are dropped entirely (no empty
`key=`); an array emits one repeated `key=value` pair per surviving element;
scalars are stringified via `String(...)`.
