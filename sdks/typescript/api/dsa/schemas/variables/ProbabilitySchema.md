# Variable: ProbabilitySchema

> `const` **ProbabilitySchema**: `brand`\<`Finite`, `"Probability"`\>

Defined in: [schemas.ts:247](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/schemas.ts#L247)

A probability / unit-interval value in the OPEN interval `(0, 1)`.

Carries a nominal `Probability` brand: a `Probability` is assignable to
`number`, but a plain `number` is not assignable to `Probability` without
going through [toProbability](../functions/toProbability) (or a deliberate cast for untrusted
input). Used at the public boundary of `BloomFilter` (`errorRate`) and
`CountMinSketch` (`epsilon`, `delta`) so an out-of-range rate is
unrepresentable at the type level.
