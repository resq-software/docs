# Type Alias: EncryptionKey

> **EncryptionKey** = `Brand`\<`string`, `"EncryptionKey"`\>

Defined in: [crypto.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/crypto.ts#L68)

A secret accepted by [encryptData](../functions/encryptData)/[decryptData](../functions/decryptData) as the
scrypt password. Mint one at the boundary where the secret enters the
process (typically from `process.env`) via [toEncryptionKey](../variables/toEncryptionKey).
