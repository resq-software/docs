# Type Alias: ModeFromOptions

> **ModeFromOptions** = `"from-options"`

Defined in: [packages/http/src/types.ts:1038](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L1038)

The second type parameter of the `responseType` overloads: never passed, and
there only so they take two. A call with one explicit type argument
(`get<User>(...)`, even `get<"text">(...)`) skips them, so that argument stays
its result type.
