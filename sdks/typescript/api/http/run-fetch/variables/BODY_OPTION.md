# Variable: BODY\_OPTION

> `const` **BODY\_OPTION**: unique `symbol`

Defined in: packages/http/src/run-fetch.ts:72

**`Internal`**

Marks a call whose body is `options.body` (`del()` and `options()`): read once
when the call runs, and sent under 4.0's rules.
