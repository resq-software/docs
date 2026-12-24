# Function: escapeCsvField()

> **escapeCsvField**(`value`, `options?`): `string`

Defined in: [validators.ts:875](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L875)

Escape one cell for CSV export.

This is the control named by the formula-injection rules. A CSV file is not inert: a
cell beginning `=`, `+`, `-`, `@`, tab or CR is evaluated as a formula by Excel,
Sheets and LibreOffice when the recipient opens it, so the payload executes on *their*
machine, outside the exporting application entirely (CWE-1236). LF and the full-width
`=` `+` `-` `@` are treated as triggers too, following the OWASP CSV Injection list,
and so is any character whose NFKC form is a trigger or part of the leading run.

Two separate jobs, in order: neutralise formula triggers with apostrophes, then apply
RFC 4180 quoting so the field cannot break the row for a reader that splits on the same
delimiter.

A trigger is neutralised wherever a reader may start a field in text: at the start of
the value, and right after each boundary inside it. The boundaries are comma,
semicolon, TAB, CR and LF; the other line separators of Python's `str.splitlines()`
(VT, FF, U+001C to U+001E, U+0085, U+2028 and U+2029); U+037E, which NFC folds onto
`;`; and each character of the delimiter. The apostrophe goes in front of the leading
run there, as it does at the start. A reader that splits on any boundary, or that
ignores quotes, therefore finds every field that starts inside the value neutralised,
in every column, even after an earlier cell has thrown it out of step. A field that
starts at a boundary at the very end of the value runs on into the file's closing quote,
delimiter or line break and then the next cell, which is neutralised in its own right.
The work is linear in the value's length.

At the start of the value, TAB, CR and LF are triggers, as OWASP lists them. After a
boundary they are leading-run characters only: a run of them in front of `=` `+` `-`
`@` or a full-width or small form is seen through and neutralised, but on their own
they lead no formula there. So `"x,\t=1"` becomes `"x,'\t'=1"`, while plain multi-line
or tab-separated text such as `"line1\r\nline2"` keeps its value.

**Numbers, booleans and bigints are never prefixed.** They came from the application's
own types and cannot carry a formula, so `-1234` exports as a negative number while
`"-1234"` exports as text. Pass numeric columns as numbers, or every negative value in
the sheet becomes a string. Every other value is treated as text, including an array or
object, whose string form repeats contents the caller may not control.

Worth knowing before relying on it:
- **Values can change after a boundary, by design.** A reader that uses the delimiter
  the file was written with shows an apostrophe inserted after a boundary as part of the
  value: `"a\n=b"` reads back as `"a\n'=b"`. Only a formula lead gets one, so text such
  as `"line1\r\nline2"`, `"a\n\nb"` or `"x,\ty"` reads back unchanged. Without it, a
  reader that splits on that boundary would start a cell there whose leading characters
  were never checked.
- The apostrophe is an Excel convention, **not** an RFC 4180 construct. Readers that do
  not implement it surface it as a literal character in the data.
- **A reader that splits on any other character is not protected.** That includes `|`,
  a space, and a character that only NFKC folds onto a boundary, such as the full-width
  comma U+FF0C. A value holding one of them followed by a trigger gets no apostrophe
  there, and is quoted only if it holds a character that requires quoting. Quoting
  protects that reader at most in the first column; in any later column, or wherever the
  value is not quoted, it starts a live cell there. Read the file with the delimiter it
  was written with.
- A field containing a comma, semicolon or TAB is quoted whatever the delimiter, and so
  is a field containing any character of a multi-character delimiter. Quoting changes no
  value, and protects only a reader in step with the writer.
- **The delimiter must play no other part in the file.** It is written between cells,
  where no apostrophe can go, and `escapeCsvField` accepts any delimiter. One containing
  `=`, `+`, `-`, `@` or a character whose NFKC form is one of them, such as their
  full-width or small forms, puts a trigger at the start of a field for a reader that
  splits on anything else: `toCsvRow(["", "1+1"], { delimiter: "=" })` is `=1+1`. One
  containing `'` lets a reader that splits on it cut the apostrophe off a neutralised
  cell. One containing `"`, CR or LF leaves the apostrophes working but breaks RFC 4180
  framing: a `"` there opens a quoted field where the writer meant a delimiter, and CR
  or LF ends the record for every RFC 4180 reader. No reader can then count on staying
  in step with the writer, which is all that quoting protects.
- NUL is removed rather than escaped, so it does not round-trip.
- Scanning the output with `scanForThreats` still reports a finding, by design:
  `CSV-FORMULA-LEAD-001` sees through the apostrophe and `CSV-DDE-001` is
  position-independent. The rules describe the *value*; this function protects the
  *file*. A clean scan is the wrong acceptance test.

## Parameters

### value

`unknown`

Cell value. `null` and `undefined` become `""`.

### options?

Optional dialect settings.

#### delimiter?

`string`

Field separator the row will be joined with. Defaults to `","`.

## Returns

`string`

The escaped field, ready to join into a row.

## Example

```ts
escapeCsvField("=WEBSERVICE(\"https://evil.example\")");
// quoted, and inert on open
escapeCsvField("a\n=1+1"); // "\"a\n'=1+1\"" — inert after the line break too
escapeCsvField("a\r\nb"); // "\"a\r\nb\"" — quoted, value unchanged
escapeCsvField(-1234); // "-1234" — a number, not a formula
```
