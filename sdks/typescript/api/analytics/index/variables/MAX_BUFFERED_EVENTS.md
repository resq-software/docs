# Variable: MAX\_BUFFERED\_EVENTS

> `const` **MAX\_BUFFERED\_EVENTS**: `100` = `100`

Defined in: [index.ts:235](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L235)

The most operations held per provider while that provider is still starting
(the `posthog-js` import in flight, or the gtag.js bootstrap not yet queued).
When the cap is reached the OLDEST operation is dropped to make room, so the
buffer can never grow without bound on a page whose provider never loads.
