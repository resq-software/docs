# Function: useConsent()

> **useConsent**(): [`UseConsentReturn`](../interfaces/UseConsentReturn)

Defined in: [react/index.ts:180](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L180)

The visitor's analytics consent, kept in sync with the singleton.

## Returns

[`UseConsentReturn`](../interfaces/UseConsentReturn)

## Example

```tsx
const { consent, decline } = useConsent();
if (consent === "granted") return <button onClick={decline}>Stop analytics</button>;
```
