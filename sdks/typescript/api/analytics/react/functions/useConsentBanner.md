# Function: useConsentBanner()

> **useConsentBanner**(): [`UseConsentBannerReturn`](../interfaces/UseConsentBannerReturn)

Defined in: [react/index.ts:242](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L242)

Headless state for an Accept/Decline consent banner. Render the banner when
`open` is true, give Accept and Decline equal prominence, and link the
site's privacy notice from it. Choosing either option closes it.

## Returns

[`UseConsentBannerReturn`](../interfaces/UseConsentBannerReturn)

## Example

```tsx
const { open, accept, decline } = useConsentBanner();
if (!open) return null;
return (
  <section aria-label="Analytics consent">
    <p>May we use analytics? <a href="/privacy">Privacy notice</a></p>
    <button onClick={decline}>Decline</button>
    <button onClick={accept}>Accept</button>
  </section>
);
```
