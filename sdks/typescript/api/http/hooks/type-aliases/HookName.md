# Type Alias: HookName

> **HookName** = [`ObserverName`](./ObserverName) \| `"retryOn"`

Defined in: packages/http/src/hooks.ts:49

**`Internal`**

Every name a hook failure is recorded under: the observers, and `retryOn`,
whose throw is isolated under `future.terminalOnError`.
