# @blockfrost/blockfrost-js

## Table of contents

### Classes

- [BlockFrostAPI](../wiki/BlockFrostAPI)
- [BlockFrostIPFS](../wiki/BlockFrostIPFS)
- [BlockfrostClientError](../wiki/BlockfrostClientError)
- [BlockfrostServerError](../wiki/BlockfrostServerError)
- [SignatureVerificationError](../wiki/SignatureVerificationError)

### Type Aliases

- [Responses](../wiki/Exports#responses)

### Functions

- [deriveAddress](../wiki/Exports#deriveaddress)
- [getFingerprint](../wiki/Exports#getfingerprint)
- [parseAsset](../wiki/Exports#parseasset)
- [verifyWebhookSignature](../wiki/Exports#verifywebhooksignature)

## Type Aliases

### Responses

Ƭ **Responses**: `Schemas`

#### Defined in

[src/index.ts:16](https://github.com/blockfrost/blockfrost-js/blob/a15e35f/src/index.ts#L16)

## Functions

### deriveAddress

▸ **deriveAddress**(`accountPublicKey`, `role`, `addressIndex`, `isTestnet`, `isByron?`): `Object`

Derives an address with derivation path m/1852'/1815'/account'/role/addressIndex
If role === 2 then it returns a stake address (m/1852'/1815'/account'/2/addressIndex)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accountPublicKey` | `string` | hex-encoded account public key |
| `role` | `number` | role within derivation path `m/1852'/1815'/account'/role/addressIndex` |
| `addressIndex` | `number` | address index within derivation path `m/1852'/1815'/account'/role/addressIndex` |
| `isTestnet` | `boolean` | Whether to derive testnet address |
| `isByron?` | `boolean` | Whether to derive Byron address (Optional, default false) |

#### Returns

`Object`

Object with bech32 address and corresponding partial derivation path `{address: string, path: [role, addressIndex]}`

| Name | Type |
| :------ | :------ |
| `address` | `string` |
| `path` | [`number`, `number`] |

#### Defined in

[src/utils/helpers.ts:25](https://github.com/blockfrost/blockfrost-js/blob/a15e35f/src/utils/helpers.ts#L25)

___

### getFingerprint

▸ **getFingerprint**(`policyId`, `assetName?`): `string`

Calculates asset fingerprint.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `policyId` | `string` | Policy Id |
| `assetName?` | `string` | hex-encoded asset name |

#### Returns

`string`

Asset fingerprint for the given policy ID and asset name.

#### Defined in

[src/utils/helpers.ts:127](https://github.com/blockfrost/blockfrost-js/blob/a15e35f/src/utils/helpers.ts#L127)

___

### parseAsset

▸ **parseAsset**(`hex`): `ParseAssetResult`

#### Parameters

| Name | Type |
| :------ | :------ |
| `hex` | `string` |

#### Returns

`ParseAssetResult`

#### Defined in

[src/utils/helpers.ts:133](https://github.com/blockfrost/blockfrost-js/blob/a15e35f/src/utils/helpers.ts#L133)

___

### verifyWebhookSignature

▸ **verifyWebhookSignature**(`webhookPayload`, `signatureHeader`, `secret`, `timestampToleranceSeconds?`): `boolean`

Verifies webhook signature

**`Throws`**

[SignatureVerificationError](../wiki/SignatureVerificationError)
Thrown if the signature is not valid.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `webhookPayload` | `unknown` | `undefined` | Buffer or stringified payload of the webhook request. |
| `signatureHeader` | `string` \| `string`[] | `undefined` | Buffer or stringified Blockfrost-Signature header. |
| `secret` | `string` | `undefined` | Auth token for the webhook. |
| `timestampToleranceSeconds` | `number` | `600` | Time tolerance affecting signature validity. Optional, by default signatures older than 600s are considered invalid. |

#### Returns

`boolean`

Boolean indicating whether the signature is valid.

#### Defined in

[src/utils/helpers.ts:159](https://github.com/blockfrost/blockfrost-js/blob/a15e35f/src/utils/helpers.ts#L159)
