# Class: Interaction

Wrapper class for interactions (likes, matches)

## Table of contents

### Constructors

- [constructor](../wiki/Interaction#constructor)

### Properties

- [chats](../wiki/Interaction#chats)
- [like](../wiki/Interaction#like)
- [matchDate](../wiki/Interaction#matchdate)
- [removeDate](../wiki/Interaction#removedate)
- [weMet](../wiki/Interaction#wemet)

### Methods

- [isDate](../wiki/Interaction#isdate)
- [isMatch](../wiki/Interaction#ismatch)
- [isRejection](../wiki/Interaction#isrejection)
- [isSentLike](../wiki/Interaction#issentlike)
- [fromRaw](../wiki/Interaction#fromraw)

## Constructors

### constructor

• **new Interaction**(`matchDate`, `removeDate`, `like`, `chats`, `weMet`): [`Interaction`](../wiki/Interaction)

#### Parameters

| Name | Type |
| :------ | :------ |
| `matchDate` | ``null`` \| `Date` |
| `removeDate` | ``null`` \| `Date` |
| `like` | ``null`` \| [`Like`](../wiki/Like) |
| `chats` | [`Message`](../wiki/Message)[] |
| `weMet` | ``null`` \| [`WeMet`](../wiki/WeMet) |

#### Returns

[`Interaction`](../wiki/Interaction)

#### Defined in

[hinge-wrapper.ts:135](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L135)

## Properties

### chats

• **chats**: [`Message`](../wiki/Message)[]

Messages the user sent (does not include comment from Like)

#### Defined in

[hinge-wrapper.ts:128](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L128)

___

### like

• **like**: ``null`` \| [`Like`](../wiki/Like)

Set if the user sent a like

#### Defined in

[hinge-wrapper.ts:123](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L123)

___

### matchDate

• **matchDate**: ``null`` \| `Date`

The timestamp when either user matched

#### Defined in

[hinge-wrapper.ts:113](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L113)

___

### removeDate

• **removeDate**: ``null`` \| `Date`

The timestamp when the user hit X or unmatched

#### Defined in

[hinge-wrapper.ts:118](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L118)

___

### weMet

• **weMet**: ``null`` \| [`WeMet`](../wiki/WeMet)

An option the user marked using the We Met feature

#### Defined in

[hinge-wrapper.ts:133](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L133)

## Methods

### isDate

▸ **isDate**(): `boolean`

Checks if the user notes that they met.

#### Returns

`boolean`

True if weMet is set with a flag of 'Yes'

#### Defined in

[hinge-wrapper.ts:181](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L181)

___

### isMatch

▸ **isMatch**(): `boolean`

Checks if the user matched with another user.

#### Returns

`boolean`

True if matchDate is set

#### Defined in

[hinge-wrapper.ts:163](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L163)

___

### isRejection

▸ **isRejection**(): `boolean`

Checks if the user hit the X or unmatched.

#### Returns

`boolean`

True if removeDate is set

#### Defined in

[hinge-wrapper.ts:172](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L172)

___

### isSentLike

▸ **isSentLike**(): `boolean`

Checks if this interaction started with a like sent
by the user

#### Returns

`boolean`

True if the interaction includes a like

#### Defined in

[hinge-wrapper.ts:154](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L154)

___

### fromRaw

▸ **fromRaw**(`data`): [`Interaction`](../wiki/Interaction)

Builds an Interaction from raw object data in matches.json

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`Interaction`](../wiki/Interaction)

A built Interaction object

#### Defined in

[hinge-wrapper.ts:191](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L191)
