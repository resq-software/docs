# Variable: MAX\_SCAN\_LENGTH

> `const` **MAX\_SCAN\_LENGTH**: `100000` = `100_000`

Defined in: [threats/engine.ts:58](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L58)

Characters scanned before truncation.

Bounds worst-case regex cost per call. Individual rules are bounded too — no
unbounded nested quantifiers — so this is a second line of defense rather than the
only one, but a 50 MB paste should not become a 50 MB × 89-rule scan regardless.
