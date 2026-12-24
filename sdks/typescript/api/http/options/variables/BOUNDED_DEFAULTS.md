# Variable: BOUNDED\_DEFAULTS

> `const` **BOUNDED\_DEFAULTS**: `Readonly`\<\{ `maxErrorBodyBytes`: `number`; `maxResponseBytes`: `number`; `maxRetryDelay`: `30000`; `retryJitter`: `"full"`; \}\>

Defined in: packages/http/src/options.ts:421

**`Internal`**

The defaults `future.boundedDefaults` gives the options it bounds, each used
only when the option is left unset: 10 MiB for a `2xx` body, 64 KiB for an
error body, full jitter, and a 30-second cap on the computed backoff.
