# Interface: EventContext

Defined in: [threats/types.ts:334](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L334)

Who and what a scan belongs to, carried through so findings can be correlated.

Modelled on OWASP AppSensor, whose argument is that application-layer intrusion
detection is about *sequences* attributed to an actor, not about individual strings. A
single `review` verdict is ordinarily noise; thirty of them from one account inside a
minute is an attack in progress, and nothing in a per-string API can express the
difference.

Every field is optional and none affects detection. The scanner does not resolve,
validate or store any of them — it echoes them onto the result so a logging or SIEM
pipeline can join findings to a request and an actor without threading a correlation id
through its own call stack.

Treat `actorId` as personal data: it reaches whatever sink the findings reach, so pass
an opaque identifier rather than an email address, or redact downstream with
`sanitizeForLogging`.

## Properties

### actorId?

> `readonly` `optional` **actorId?**: `string`

Defined in: [threats/types.ts:338](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L338)

The authenticated principal, if any. Opaque — never an email address.

***

### requestId?

> `readonly` `optional` **requestId?**: `string`

Defined in: [threats/types.ts:336](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L336)

Correlates every finding raised while handling one request.

***

### sessionId?

> `readonly` `optional` **sessionId?**: `string`

Defined in: [threats/types.ts:340](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L340)

The session the request belongs to, for sequence detection across requests.

***

### source?

> `readonly` `optional` **source?**: [`InputSource`](../type-aliases/InputSource)

Defined in: [threats/types.ts:342](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L342)

Where the value entered the application.
