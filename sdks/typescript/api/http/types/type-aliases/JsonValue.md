# Type Alias: JsonValue

> **JsonValue** = `string` \| `number` \| `boolean` \| `null` \| \{\[`key`: `string`\]: `JsonValue`; \} \| readonly `JsonValue`[]

Defined in: [packages/http/src/types.ts:1063](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L1063)

A JSON-serialisable value: the recursive shape `bodyType: "json"` (the
default) accepts and `HttpClientRequest.bodyJson` can encode.
