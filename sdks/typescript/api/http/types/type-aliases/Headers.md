# Type Alias: Headers

> **Headers** = `Schema.Schema.Type`\<*typeof* `Headers`\>

Defined in: [packages/http/src/types.ts:1140](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L1140)

HTTP headers as a flat map of string names to single string values. Multi-value
headers are not modelled here — pass a pre-joined string. Header-name case is
preserved as given; no normalisation is applied at this layer.
