# Type Alias: RequiredKeys\<T\>

> **RequiredKeys**\<`T`\> = `{ [K in keyof T]-?: EmptyShape extends Pick<T, K> ? never : K }`\[keyof `T`\]

Defined in: [packages/types/src/object.ts:319](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L319)

The union of the keys of `T` that must be present — every key declared without
a `?` modifier.

**When to use**

Use it when you need the *set* of required keys as a type: to build a
"supply at least these" parameter, to split a config into its mandatory and
optional halves, or to assert in a type test that a refactor did not quietly
make a field optional. `IsOptionalKey` in `@resq-systems/types/logic` answers
the same question one key at a time; this is the whole set at once.

**Details**

The `-?` in the mapped type strips optionality before the probe runs, so
`EmptyShape extends Pick<T, K>` is decided by the *original* declaration
rather than by a modifier the mapped type re-applied. Under this package's
`exactOptionalPropertyTypes` the distinction is sharp: `{ a?: string }` may
omit the key, `{ a: string | undefined }` must supply it explicitly, and they
are not the same type.

**Gotchas**

Not distributive over a union — `keyof (A | B)` is the *intersection* of the
two key sets, so `RequiredKeys<{ a: 1 } | { b: 2 }>` is `never`. Distribute
first if that is not what you want.

An index signature is reported as **optional**, never required:
`RequiredKeys<{ [k: string]: number }>` is `never` and
`OptionalKeys<{ [k: string]: number }>` is `string`. That follows from the
probe — the empty object type satisfies an index signature through TypeScript's
implicit-index-signature rule — and it is the right answer, since no *specific*
key of such a type is ever mandatory.

Both are meant for object types. On an array or tuple, `keyof T` also carries
`length` and every `Array.prototype` member, so the answer is not the
positional key set you would expect; reach for `Length` from
`collection.ts` when what you actually want is tuple arity.

**Example** (Splitting a config into its mandatory and optional halves)

```ts
interface Config {
	readonly url: string;
	readonly retries?: number;
	readonly timeout: number | undefined;
}

type Mandatory = RequiredKeys<Config>; // "url" | "timeout"
type Defaults = Pick<Config, OptionalKeys<Config>>; // { readonly retries?: number }
```

## Type Parameters

### T

`T`

The object type to partition.

## See

 - [OptionalKeys](./OptionalKeys) — the other half of the partition.
 - [RequireAtLeastOne](./RequireAtLeastOne)
 - [RequireExactlyOne](./RequireExactlyOne)

## Since

0.2.0
