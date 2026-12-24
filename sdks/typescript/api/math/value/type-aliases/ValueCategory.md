# Type Alias: ValueCategory

> **ValueCategory** = `"lvalue"` \| `"prvalue"`

Defined in: [packages/math/src/value.ts:39](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/value.ts#L39)

Value-category tag borrowed from C++ terminology: `prvalue` for freshly
computed results and `lvalue` for addressable operands. Purely advisory
metadata carried on [Value](./Value) — the evaluator never reads it, so it does
not affect any result. Every constructor here stamps `"prvalue"`.
