# Type Alias: InputVariantKind

> **InputVariantKind** = `"raw"` \| `"nfc"` \| `"nfkc"` \| `"percent_decoded"` \| `"html_decoded"`

Defined in: [threats/types.ts:208](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L208)

Which representation of the input a rule matched against.

Attack signatures are routinely bypassed by encoding, so the scanner evaluates a
small, bounded set of representations rather than the raw bytes alone. Findings
record which one matched, so operators can tell "the request literally contained
`../`" apart from "the request contained `%2e%2e%2f`, which only becomes `../` if
a downstream component decodes it".
