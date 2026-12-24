# Type Alias: GtagEventParams

> **GtagEventParams** = `Readonly`\<`Record`\<`string`, `GtagParamValue`\>\>

Defined in: [index.ts:176](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L176)

Flat parameter bag for `gtag("event", …)` and `gtag("set", …)`. Values are
primitives only — primitivesOnly enforces this at runtime; the type
enforces it at the call site.
