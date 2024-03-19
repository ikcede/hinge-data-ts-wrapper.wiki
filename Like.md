# Class: Like

Wrapper class for a like interaction

## Table of contents

### Constructors

- [constructor](../wiki/Like#constructor)

### Properties

- [comment](../wiki/Like#comment)
- [timestamp](../wiki/Like#timestamp)

### Methods

- [fromRaw](../wiki/Like#fromraw)

## Constructors

### constructor

• **new Like**(`comment`, `timestamp`): [`Like`](../wiki/Like)

#### Parameters

| Name | Type |
| :------ | :------ |
| `comment` | `string` |
| `timestamp` | ``null`` \| `Date` |

#### Returns

[`Like`](../wiki/Like)

#### Defined in

[hinge-wrapper.ts:248](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L248)

## Properties

### comment

• **comment**: `string`

Any comment the user sent with the like

#### Defined in

[hinge-wrapper.ts:241](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L241)

___

### timestamp

• **timestamp**: ``null`` \| `Date`

The recorded time of the Like being sent

#### Defined in

[hinge-wrapper.ts:246](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L246)

## Methods

### fromRaw

▸ **fromRaw**(`data`): [`Like`](../wiki/Like)

Builds a Like from raw object data in matches.json

Note that these are only likes sent by the user as
received likes are implied

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`Like`](../wiki/Like)

A build Like object

#### Defined in

[hinge-wrapper.ts:262](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L262)
