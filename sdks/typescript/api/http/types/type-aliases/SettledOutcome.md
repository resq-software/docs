# Type Alias: SettledOutcome

> **SettledOutcome** = `"success"` \| `"failure"` \| `"interrupted"`

Defined in: packages/http/src/types.ts:142

How a call ended, as [FetcherOptions.onSettled](../interfaces/FetcherOptions#onsettled) reports it:
- `"success"`: it resolved;
- `"failure"`: it failed, pre-flight rejections included;
- `"interrupted"`: it was interrupted (by the caller, or an Effect timeout
  around it) before it resolved or failed. The `signal` is not an
  interruption: it fails the call as `kind: "aborted"`.
