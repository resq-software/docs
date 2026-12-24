# Type Alias: PreflightOptions

> **PreflightOptions** = `Pick`\<[`FetcherOptions`](../../types/interfaces/FetcherOptions), `"retries"` \| `"retryDelay"` \| `"retryJitter"` \| `"maxRetryDelay"` \| `"retryBudget"` \| `"originLimit"` \| `"timeout"` \| `"deadline"` \| `"maxRetryAfter"` \| `"maxErrorBodyChars"` \| `"maxResponseBytes"` \| `"maxErrorBodyBytes"` \| `"maxRedirects"` \| `"redactedQueryParams"` \| `"baseUrl"` \| `"originHeaders"` \| `"allowedHosts"` \| `"blockedHosts"` \| `"signal"` \| `"onAttemptError"` \| `"onRetry"` \| `"onAttempt"` \| `"onSettled"` \| `"onError"` \| `"retryOn"` \| `"headers"` \| `"validation"` \| `"bodyType"` \| `"responseType"` \| `"tracing"` \| `"idempotencyKey"` \| `"future"`\> & `object`

Defined in: [packages/http/src/preflight.ts:76](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/preflight.ts#L76)

**`Internal`**

Options the pre-flight checks read; none depends on the response type.

## Type Declaration

### \[CLIENT\_POLICY\]?

> `readonly` `optional` **\[CLIENT\_POLICY\]?**: [`ClientPolicy`](../../options/interfaces/ClientPolicy)

A `makeFetcher` client's host lists and redaction names, when the call is one of its.
