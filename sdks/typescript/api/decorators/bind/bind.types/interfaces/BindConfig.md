# Interface: BindConfig

Defined in: [bind/bind.types.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/bind/bind.types.ts#L40)

Configuration options describing a bind strategy.

A single flag selecting when the binding happens; an absent [lazy](#lazy) means
"use the default strategy" rather than a distinct third mode.

## Example

```typescript
// Lazy binding (default) - binds on first access
const lazyConfig: BindConfig = { lazy: true };

// Eager binding - binds immediately
const eagerConfig: BindConfig = { lazy: false };
```

## Properties

### lazy?

> `optional` **lazy?**: `boolean`

Defined in: [bind/bind.types.ts:45](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/bind/bind.types.ts#L45)

If true, the method is bound lazily on first access.
If false (default), the method is bound at decoration time.
