# Function: useAnalytics()

> **useAnalytics**(): [`UseAnalyticsReturn`](../interfaces/UseAnalyticsReturn)

Defined in: [react/index.ts:302](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L302)

Component-level access to the analytics surface.

Does **not** subscribe to React state — calls to `track` are pure
side effects, so the hook is safe to call once per component
without causing re-renders.

## Returns

[`UseAnalyticsReturn`](../interfaces/UseAnalyticsReturn)

## Example

```tsx
const { track } = useAnalytics();
<button onClick={() => track("cta_clicked", { id: "hero" })}>Click</button>
```
