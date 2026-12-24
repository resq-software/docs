# Function: validatePersonName()

> **validatePersonName**(`input`): `boolean`

Defined in: [validators.ts:1095](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L1095)

Validate a human name field.

The policy is an allowlist of what a name is made of — letters in any script,
combining marks, apostrophes, hyphens, periods, spaces — plus a length bound and a
bidirectional-control check. Nothing that passes it can carry an injection payload,
because `<`, `(`, `;`, `$`, `=`, and every digit are already excluded.

It deliberately does **not** run SQL, path-traversal, or confusable detectors. A
name is not a query, a path, or a protected identifier, and subjecting one to those
checks rejects real people: the previous implementation ran the homoglyph detector
here, which failed any name containing а, е, о, р, с, or х — that is, most Russian,
Ukrainian, Bulgarian, Serbian, and Greek names.

Encode the value at whatever sink it eventually reaches. That is what makes it safe;
this function only establishes that it is a name.

## Parameters

### input

`string`

Candidate name.

## Returns

`boolean`

`true` when the value is a plausible name.

## Example

```ts
validatePersonName("O'Brien");            // true
validatePersonName("José García");        // true
validatePersonName("Ольга Иванова");      // true
validatePersonName("John123");            // false
validatePersonName("<script>x</script>"); // false
```
