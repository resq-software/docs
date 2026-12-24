# Function: resolveRedirectTarget()

> **resolveRedirectTarget**(`target`, `options?`): [`RedirectVerdict`](../type-aliases/RedirectVerdict)

Defined in: [controls/redirect.ts:129](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/redirect.ts#L129)

Decide whether a caller-supplied value may be used as a redirect destination.

The classic post-login `?next=` bug (CWE-601): a value that looks like a path but
resolves to another origin, so the site itself delivers the victim to the attacker
with its own credibility attached.

An **allowlist**, per the OWASP Unvalidated Redirects and Forwards cheat sheet. Two
things are accepted: a same-site path beginning with a single slash, and — only when
`allowedHosts` names the host — an absolute `http`/`https` URL. Everything else is
refused with a reason, including the schemes that never belong in a `Location` header.

Percent-encoded control bytes are **accepted deliberately**: `%0d%0a` stays literal in
a `Location` value and does not split a header, so refusing it would reject ordinary
URLs whose paths carry encoded data.

## Parameters

### target

`string`

Untrusted destination, typically a query parameter.

### options?

[`RedirectPolicyOptions`](../interfaces/RedirectPolicyOptions) = `{}`

Policy. Absolute URLs are refused unless `allowedHosts` names the host.

## Returns

[`RedirectVerdict`](../type-aliases/RedirectVerdict)

A discriminated verdict: the trimmed target, or the reason it was refused.

## Example

```ts
resolveRedirectTarget("/dashboard?tab=recent");
// { allowed: true, target: "/dashboard?tab=recent" }

resolveRedirectTarget("https://partner.example/sso", { allowedHosts: ["partner.example"] });
// { allowed: true, target: "https://partner.example/sso" }
```
