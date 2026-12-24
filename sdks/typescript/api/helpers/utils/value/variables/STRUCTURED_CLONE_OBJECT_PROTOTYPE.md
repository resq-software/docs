# Variable: STRUCTURED\_CLONE\_OBJECT\_PROTOTYPE

> `const` **STRUCTURED\_CLONE\_OBJECT\_PROTOTYPE**: `any`

Defined in: [packages/helpers/src/utils/value.ts:121](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/value.ts#L121)

**`Internal`**

The prototype object used by structuredClone for cloned objects.
When we patch structuredClone in jsdom for testing (see https://github.com/jsdom/jsdom/issues/3363),
the Object that is used as a prototype for the cloned object is not the same as the Object in
the code under test (that comes from jsdom's fake global context). This constant is used in
our code to work around this case.

This is also the case for Array prototype, but that problem can be worked around with an
Array.isArray() check.
