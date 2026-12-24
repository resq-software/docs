# Interface: ClientPolicy

Defined in: [packages/http/src/options.ts:86](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L86)

**`Internal`**

The part of a `makeFetcher` client's defaults that a call's options are
checked against on top of its own: the host lists and the query parameter
names to redact. Pre-flight and every redirect hop read it from the run's
options under [CLIENT\_POLICY](../variables/CLIENT_POLICY), so a call that sets its own list, an
empty one or one that is not a list, still gets the defaults' checks.

## Properties

### allowedHosts

> `readonly` **allowedHosts**: readonly [`HostPattern`](../../url/type-aliases/HostPattern)[]

Defined in: [packages/http/src/options.ts:87](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L87)

***

### blockedHosts

> `readonly` **blockedHosts**: readonly [`HostPattern`](../../url/type-aliases/HostPattern)[]

Defined in: [packages/http/src/options.ts:88](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L88)

***

### redactedQueryParams

> `readonly` **redactedQueryParams**: readonly (`string` \| `RegExp`)[]

Defined in: [packages/http/src/options.ts:89](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L89)
