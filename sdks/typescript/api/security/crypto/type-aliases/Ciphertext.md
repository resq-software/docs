# Type Alias: Ciphertext

> **Ciphertext** = `Brand`\<`string`, `"Ciphertext"`\>

Defined in: [crypto.ts:61](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/crypto.ts#L61)

Base64 AES-256-GCM payload produced by [encryptData](../functions/encryptData) — the
`salt | iv | authTag | ciphertext` envelope. Only [decryptData](../functions/decryptData)
should consume a value of this type; read one back from storage through
[toCiphertext](../variables/toCiphertext).
