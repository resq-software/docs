# Type Alias: MockBodyEnding

> **MockBodyEnding** = `"complete"` \| `"hang"` \| `"reset"`

Defined in: packages/http/src/testing/reply.ts:41

What happens once a reply's body has been sent: `complete` ends it,
`hang` leaves it open forever (a stalled download), and `reset` drops the
connection, which the fetcher reports as `kind: "transport"` with
`reason: "body-read"`.
