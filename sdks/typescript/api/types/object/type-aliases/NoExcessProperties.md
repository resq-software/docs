# Type Alias: NoExcessProperties\<T, U\>

> **NoExcessProperties**\<`T`, `U`\> = `T` & `Readonly`\<`Record`\<`Exclude`\<keyof `U`, keyof `T`\>, `never`\>\>

Defined in: [packages/types/src/object.ts:257](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L257)

Forbid keys that `T` does not declare, by typing every extra key of the
candidate `U` as `never`.

**When to use**

Use it on a generic factory, builder, or client constructor that takes an
options bag. TypeScript's excess-property check fires only when a *fresh
object literal* is assigned to a **known** type; the moment that bag flows
through a type parameter the check evaporates and a typo'd key is silently
accepted. This puts the check back.

**Details**

It is only meaningful in the self-referential (F-bounded) position
`<const U extends NoExcessProperties<Shape, U>>`. `U` is inferred from the
literal at the call site and then fed back in, so `Exclude<keyof U, keyof T>`
names precisely the keys the caller invented. Declared optional keys of `T`
stay optional, and when `U` has no extra keys the extra half is
`Record<never, never>` — an intersection with the empty object, i.e. `T`
unchanged. Writing `NoExcessProperties<A, B>` for two *fixed* types is legal
but pointless: nothing infers `U`, so nothing is rejected that a plain `A`
would not already reject.

**Gotchas**

It rejects the extra key rather than removing it, so the diagnostic lands on
that property as "not assignable to type `never`" — accurate, but it reads
oddly the first time. It constrains only the *key set*: use it together with
the shape, never instead of it. The result is a live intersection, not a
flattened object — `NoExcessProperties<{ a: number }, { a: number }>` is
`{ a: number } & Readonly<Record<never, never>>`, which is *mutually
assignable* with `{ a: number }` but not `Equal` to it. Wrap it in
[Simplify](./Simplify) when the hover text matters.

**Example** (Rejecting a typo'd option that passes through a generic factory)

```ts
type Options = { readonly retries: number; readonly timeoutMs?: number };

declare function configure<const U extends NoExcessProperties<Options, U>>(options: U): void;

configure({ retries: 3 });                 // ✓
configure({ retries: 3, timeoutMs: 50 });  // ✓
configure({ retries: 3, timoutMs: 50 });   // ✗ — `timoutMs` is not an option
```

## Type Parameters

### T

`T`

The permitted shape.

### U

`U`

The candidate type, normally inferred from the call site.

## See

 - [Without](./Without) — the same "these keys must be absent" device, used to build [XOR](./XOR).
 - [RequireExactlyOne](./RequireExactlyOne) when the keys are all known and the rule is mutual exclusion.

## Since

0.2.0
