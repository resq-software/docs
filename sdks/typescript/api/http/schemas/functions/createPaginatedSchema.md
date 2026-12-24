# Function: createPaginatedSchema()

## Call Signature

> **createPaginatedSchema**\<`S`\>(`itemSchema`): `Struct`\<\{ `data`: `$Array`\<`S`\>; `pagination`: `Struct`\<\{ `page`: `Number`; `pageSize`: `Number`; `total`: `Number`; `totalPages`: `Number`; \}\>; \}\>

Defined in: [packages/http/src/schemas.ts:51](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/schemas.ts#L51)

Build a paginated-list schema:

```
{ data: T[], pagination: { page, pageSize, total, totalPages } }
```

Pass to `options.schema` to validate paginated endpoints in a
single declarative call.

### Type Parameters

#### S

`S` *extends* `Top`

Item schema. Any schema is accepted (including one typed only as
`Schema.Schema<T>`, as before). The result is typed from the argument: a service-free
`Schema.Codec<T, E>` yields a result usable with `Schema.decodeUnknown*` and the fetcher
`schema` option, while a bare `Schema.Schema<T>` keeps its erased encoded/services types.
The earlier explicit form, `createPaginatedSchema<Item>(ItemSchema)`, still type-checks
through a compatibility overload.

### Parameters

#### itemSchema

`S`

### Returns

`Struct`\<\{ `data`: `$Array`\<`S`\>; `pagination`: `Struct`\<\{ `page`: `Number`; `pageSize`: `Number`; `total`: `Number`; `totalPages`: `Number`; \}\>; \}\>

### Example

```ts
const Page = createPaginatedSchema(UserSchema);
const page = yield* get("/api/users?page=1", { schema: Page });
```

## Call Signature

> **createPaginatedSchema**\<`T`\>(`itemSchema`): `Struct`\<\{ `data`: `$Array`\<`Schema`\<`T`\>\>; `pagination`: `Struct`\<\{ `page`: `Number`; `pageSize`: `Number`; `total`: `Number`; `totalPages`: `Number`; \}\>; \}\>

Defined in: [packages/http/src/schemas.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/schemas.ts#L52)

Build a paginated-list schema:

```
{ data: T[], pagination: { page, pageSize, total, totalPages } }
```

Pass to `options.schema` to validate paginated endpoints in a
single declarative call.

### Type Parameters

#### T

`T`

### Parameters

#### itemSchema

`Schema`\<`T`\>

### Returns

`Struct`\<\{ `data`: `$Array`\<`Schema`\<`T`\>\>; `pagination`: `Struct`\<\{ `page`: `Number`; `pageSize`: `Number`; `total`: `Number`; `totalPages`: `Number`; \}\>; \}\>

### Example

```ts
const Page = createPaginatedSchema(UserSchema);
const page = yield* get("/api/users?page=1", { schema: Page });
```
