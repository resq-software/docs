# Function: clearGa4Cookies()

> **clearGa4Cookies**(`cookieDomain?`): `void`

Defined in: [consent.ts:103](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/consent.ts#L103)

Delete Google Analytics' first-party cookies (`_ga`, `_ga_<stream>`), on the
current host and, when given, on the shared cookie domain. Used when a
visitor withdraws consent. A no-op outside the browser.

## Parameters

### cookieDomain?

`string`

The cross-subdomain domain the cookies were set on, if any.

## Returns

`void`
