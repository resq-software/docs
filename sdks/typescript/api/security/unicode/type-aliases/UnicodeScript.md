# Type Alias: UnicodeScript

> **UnicodeScript** = `"Latin"` \| `"Greek"` \| `"Cyrillic"` \| `"Armenian"` \| `"Hebrew"` \| `"Arabic"` \| `"Devanagari"` \| `"Bengali"` \| `"Tamil"` \| `"Thai"` \| `"Georgian"` \| `"Han"` \| `"Hiragana"` \| `"Katakana"` \| `"Hangul"` \| `"Bopomofo"` \| `"Cherokee"` \| `"Other"`

Defined in: [unicode/index.ts:55](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L55)

Scripts the analyzer distinguishes.

Not the full ISO 15924 list — it covers the scripts that actually appear in
identifier-spoofing work, plus the CJK set needed to model UTS #39's Highly
Restrictive level correctly.
