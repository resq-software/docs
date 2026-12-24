# Type Alias: InputSource

> **InputSource** = `"http.query"` \| `"http.body"` \| `"http.header"` \| `"http.path"` \| `"http.cookie"` \| `"websocket.message"` \| `"cli.argument"` \| `"file.upload"` \| `"database"` \| `"external.api"` \| `"internal"`

Defined in: [threats/types.ts:303](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L303)

Where an untrusted value entered the application.

The counterpart to [ThreatContext](./ThreatContext), which names the *sink*. A context says where
a value is going and decides which rules run; a source says where it came from and
decides nothing — it is carried through so a finding can be attributed later.

Both halves together are what makes a finding actionable: "SQL keywords in a value
bound to a SQL query" is a bug report, while "SQL keywords arriving in a query
parameter from one account, forty times in a minute" is an incident.
