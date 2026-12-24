# Changelog notes

Editorial prose for the SDK changelog, keyed by month. `scripts/build_changelog.py`
splices each `## YYYY-MM` section into that month's `<Update>` entry, above the
version tables. The version tables themselves are generated from release data
and must not be hand-edited.

Add a section only when a release deserves narrative — a migration, a new
package, a breaking change. Months with no section render as version tables
alone.

Note bodies must not use `##` headings: the generator emits one `##` per
ecosystem for the version tables, and a note heading at the same level would
collide. Use bold leads and prose instead. Markdown is emitted verbatim, so
keep it valid MDX.

## 2026-12

No new major versions, but check these before you upgrade.

**`@resq-systems/http` needs a newer `effect`.** From `3.1.0`, install `effect`
`4.2.1` or later, and `@effect/platform-bun` `4.2.1` or later if you use it.

**Security fixes in `@resq-systems/http` `3.2.0`.** It fixes bypasses of the
host allow and block lists, and stops `Authorization` and other headers from a
provided `FetchHttpClient.RequestInit` reaching a cross-origin redirect target.
Outside browser pages and workers, a request with host lists or origin headers
now follows redirects in the fetcher and checks every hop. In a browser page or
worker, a request with origin headers fails on any redirect, and one with only
host lists leaves redirects to the browser, which does not check the hops.

**`@resq-systems/http` `3.3.0` honors `signal`.** The option was accepted but
ignored before. A call whose signal has already fired, or fires while the call
runs, now fails.

**`@resq-systems/map` `4.0.1` raises the telemetry peer.** If you use
`@resq-systems/telemetry`, upgrade it to `0.5.0` or later.

**Security fixes in `@resq-systems/security` `3.0.3`.** It fixes gaps in the
sanitizers, outbound URL checks, upload type detection, and GraphQL request
analysis. It also requires `dompurify` `3.5` or later. See the
[package changelog](https://github.com/resq-software/npm/blob/master/packages/security/CHANGELOG.md)
for the full list.

## 2026-10

**New majors require stable `effect` 4.** This applies to
`@resq-systems/security` `3.0.0`, `@resq-systems/dsa` `3.0.0`,
`@resq-systems/http` `3.0.0`, `@resq-systems/email-templates` `2.0.0`, and
`@resq-systems/rate-limiting` `1.0.0`. To upgrade:

- Install `effect` `4.0.0` or later. Beta releases no longer satisfy the peer
  range.
- If you use `@effect/platform-bun` with `http`, install `4.0.0` or later.
- In your own code, import the HTTP client from `effect/http`.
- Upgrade these packages together. `rate-limiting` `1.0.0` depends on `dsa` `3`.

**Detection fix in `@resq-systems/security`.** Version `3.0.2` detects injection
patterns separated by more than eight whitespace characters.

## 2026-09

**`@resq-systems/analytics` `3.0.0` is opt-in.** Nothing loads and nothing is
sent until the visitor accepts. `track`, `identify`, and `pageview` do nothing
until then. Show an accept and decline banner that calls `grantConsent()` or
`denyConsent()`, and link your privacy notice from it. In React, you can build
the banner with `useConsentBanner` from `@resq-systems/analytics/react`.

**`@resq-systems/map` `4.0.0` makes `Asset.heading` optional.** Handle
`undefined` wherever you read it. An asset without a heading now draws a
non-directional mark instead of an arrow that points north.

## 2026-08

**`@resq-systems/security` `2.0.0` changes threat detection.**

- If you construct `ThreatFinding` objects, add `ruleId`, `severity`,
  `confidence`, `primaryControl`, and `variant`.
- `containsXSSPatterns` no longer reports prototype pollution. Call
  `containsPrototypePollution` for that.
- Homoglyph detection now flags mixed scripts. Text in a single script passes.
- `validateSafeName` (now `validatePersonName`) checks a name against an allowed
  character list and for bidirectional controls. It no longer runs SQL, path
  traversal, or homoglyph detectors, so apply the controls each output needs.
- `detectThreatPatterns` is deprecated. Use `scanForThreats` from
  `@resq-systems/security/threats` with explicit `contexts`.

**`@resq-systems/map` `2.0.0` and `3.0.0` raise the telemetry peer.** Install
`@resq-systems/telemetry` `0.3.0` or later for map `2`, and `0.4.0` or later
for map `3`.

**`@resq-systems/email-templates` `1.0.0` validates marketing sends.** A payload
with `category: "marketing"` must include `unsubscribeUrl`.

## 2026-07

**npm scope moved to `@resq-systems`.** The TypeScript packages moved from the
`@resq-sw` scope to `@resq-systems` on 12 July 2026. Version numbers do not
line up between the two scopes.
**`@resq-sw` is not deprecated on npm, so old installs still resolve, to
stale versions, without a warning.** See the [TypeScript SDK](/sdks/typescript) page for migration
steps. `@resq-systems/math` and `@resq-systems/types` are new packages with no
`@resq-sw` predecessor.

**Type changes in the first `@resq-systems` majors.** `analytics`, `dsa`,
`http`, and `security` reached `2.0.0` or later the same month, so TypeScript
may report errors when you migrate:

- `dsa`: create probability, latitude, and longitude values with
  `toProbability`, `toLatitude`, and `toLongitude`. A `PriorityQueue` of
  non-comparable elements needs a `compareFn`.
- `http`: `allowedHosts` and `blockedHosts` take `HostPattern` values, which are
  lowercase hosts or `*.` suffixes. Request bodies are JSON or `FormData`.
- `analytics`: create `cookieDomain` values with `toCookieDomain`.
- `security`: crypto functions take branded inputs, for example
  `toEncryptionKey` for keys.



## 2026-04

**Rust CLI tools renamed.** Four CLI tools were renamed on 3 April 2026.
The old names are not available on crates.io. The new names start at
`0.1.10` and continue the version series.

| Was | Now |
|-----|-----|
| `resq-bin-explorer` | `resq-bin` |
| `resq-cleanup` | `resq-clean` |
| `resq-flamegraph` | `resq-flame` |
| `resq-perf-monitor` | `resq-perf` |

## 2026-03

First public releases across the SDK ecosystems.
