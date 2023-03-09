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

[src/index.ts:16](https://github.com/blockfrost/blockfrost-js/blob/70579e8/src/index.ts#L16)

## Functions

### deriveAddress

▸ **deriveAddress**(`accountPublicKey`, `role`, `addressIndex`, `isTestnet`, `isByron?`): `Object`

Derives an address with derivation path m/1852'/1815'/account'/role/addressIndex
If role === 2 then it returns a stake address (m/1852'/1815'/account'/2/addressIndex)

**`Returns`**

Object with bech32 address and corresponding partial derivation path `{address: string, path: [role, addressIndex]}`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accountPublicKey` | `string` |
| `role` | `number` |
| `addressIndex` | `number` |
| `isTestnet` | `boolean` |
| `isByron?` | `boolean` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `address` | `string` |
| `path` | [`number`, `number`] |

#### Defined in

[src/utils/helpers.ts:20](https://github.com/blockfrost/blockfrost-js/blob/70579e8/src/utils/helpers.ts#L20)

___

### getFingerprint

▸ **getFingerprint**(`policyId`, `assetName?`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `policyId` | `string` |
| `assetName?` | `string` |

#### Returns

`string`

#### Defined in

[src/utils/helpers.ts:115](https://github.com/blockfrost/blockfrost-js/blob/70579e8/src/utils/helpers.ts#L115)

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

[src/utils/helpers.ts:121](https://github.com/blockfrost/blockfrost-js/blob/70579e8/src/utils/helpers.ts#L121)

___

### verifyWebhookSignature

▸ **verifyWebhookSignature**(`webhookPayload`, `signatureHeader`, `secret`, `timestampToleranceSeconds?`): `boolean`

Verifies webhook signature

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `webhookPayload` | `unknown` | `undefined` | Buffer or stringified payload of the webhook request (). |
| `signatureHeader` | `string` \| `string`[] | `undefined` | Buffer or stringified Blockfrost-Signature header. |
| `secret` | `string` | `undefined` | Auth token for the webhook. |
| `timestampToleranceSeconds` | `number` | `600` | Time tolerance affecting signature validity. Optional, by default signatures older than 600s are considered invalid. |

#### Returns

`boolean`

Boolean indicating whether the signature is valid.

#### Defined in

[src/utils/helpers.ts:145](https://github.com/blockfrost/blockfrost-js/blob/70579e8/src/utils/helpers.ts#L145)
