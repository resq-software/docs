# Interface: ObfuscatedLink

Defined in: [packages/helpers/src/browser/html-entities.ts:111](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/html-entities.ts#L111)

Result of [obfuscateLink](../functions/obfuscateLink): a RAW (un-encoded) `href` suitable for
an anchor's `href` attribute, paired with entity-encoded visible text.

Note: `href` is intentionally NOT entity-encoded — browsers require a
literal `mailto:`/`tel:` URI in the attribute. Only `encodedText` is
obfuscated to deter naive scrapers of the rendered DOM.

## Properties

### encodedText

> **encodedText**: [`HtmlEntityEncoded`](../type-aliases/HtmlEntityEncoded)

Defined in: [packages/helpers/src/browser/html-entities.ts:115](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/html-entities.ts#L115)

Entity-encoded visible link text (see [HtmlEntityEncoded](../type-aliases/HtmlEntityEncoded)).

***

### href

> **href**: `string`

Defined in: [packages/helpers/src/browser/html-entities.ts:113](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/html-entities.ts#L113)

RAW, un-encoded URI for the anchor `href` attribute.
