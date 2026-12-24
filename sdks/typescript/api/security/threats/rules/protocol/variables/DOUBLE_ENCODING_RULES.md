# Variable: DOUBLE\_ENCODING\_RULES

> `const` **DOUBLE\_ENCODING\_RULES**: readonly [`ThreatRule`](../../../types/interfaces/ThreatRule)[]

Defined in: [threats/rules/protocol.ts:175](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/rules/protocol.ts#L175)

Double percent-encoding.

`%253Cscript%253E` decodes once to `%3Cscript%3E` and twice to `<script>`. The
scanner decodes once, so the payload was invisible to every signature — verified at
0/allow before this rule existed. The traversal case had an explicit
`%252e%252e%252f` rule; nothing covered the general class.

Its own category rather than a subtype of whatever it eventually decodes to: at scan
time the eventual sink is unknown, and the signal — "this input is shaped to survive
one decoding pass" — is itself the finding. The real fix is to decode exactly once,
at a defined boundary, and never again.
