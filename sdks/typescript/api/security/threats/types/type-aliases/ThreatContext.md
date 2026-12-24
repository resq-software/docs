# Type Alias: ThreatContext

> **ThreatContext** = `"general_text"` \| `"html"` \| `"sql"` \| `"nosql"` \| `"shell"` \| `"filesystem"` \| `"url"` \| `"url_parameter"` \| `"http_header"` \| `"jwt"` \| `"identifier"` \| `"object_merge"` \| `"template"` \| `"xml"` \| `"ldap"` \| `"xpath"` \| `"spreadsheet"` \| `"log"` \| `"llm_prompt"`

Defined in: [threats/types.ts:108](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L108)

The sink a value is destined for. Rules declare which contexts they apply to, and
the scanner only evaluates rules matching the caller's declared contexts.

This is the single most important false-positive control in the package: a
biography containing `C:\Windows`, a support ticket containing `1=1`, and a code
snippet containing `eval(` are all perfectly legitimate `general_text`. They are
only suspicious when the value actually reaches a filesystem, SQL, or HTML sink.

- `general_text` — free-form prose. Only near-universally hostile signals apply
  (invisible/bidirectional control characters, null bytes).
- `html` — rendered as HTML or interpolated into markup.
- `sql` / `nosql` — reaches a database query builder or driver.
- `shell` — reaches a child process, especially with `shell: true`.
- `filesystem` — becomes part of a path passed to `fs`.
- `url` — fetched server-side, or used to build such a request.
- `url_parameter` — a *single value* about to be concatenated into a query string.
  Distinct from `url`, where `&name=` is the normal grammar rather than evidence of
  an injected parameter — the same distinction `http_header` draws against a whole
  request.
- `http_header` — written into an HTTP or email header value.
- `jwt` — a JSON Web Token, or an already-decoded JWT header. Scoped narrowly on
  purpose: re-scanning a whole opaque token with every detector is the
  run-everything-against-everything anti-pattern this package exists to avoid. To
  check a `kid` or `jku` claim, extract it and declare *its* real sink
  (`filesystem`, `sql`, `url`).
- `identifier` — a username, domain, org name, package name, or brand-adjacent
  label where confusable-glyph collisions matter.
- `object_merge` — parsed into an object graph that is then merged, cloned, or
  assigned property-by-property (`Object.assign`, `lodash.merge`, query-string
  expansion). This is prototype pollution's actual sink.
- `template` — concatenated into template *source* (as opposed to passed as data).
- `xml` — parsed by an XML/SOAP/SVG parser.
- `ldap` / `xpath` — becomes part of an LDAP filter/DN or an XPath expression.
- `spreadsheet` — exported to CSV/XLSX and opened by a spreadsheet application.
- `log` — written to a line-based or structured log sink.
- `llm_prompt` — concatenated into an LLM prompt or reachable by a tool-using agent.
