# Type Alias: HookName

> **HookName** = [`ObserverName`](./ObserverName) \| `"retryOn"`

Defined in: [packages/http/src/hooks.ts:49](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/hooks.ts#L49)

**`Internal`**

Every name a hook failure is recorded under: the observers, and `retryOn`,
whose throw is isolated under `future.terminalOnError`.
