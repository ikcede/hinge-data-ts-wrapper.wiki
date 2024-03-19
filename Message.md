# Class: Message

Wrapper class for chat messages

## Table of contents

### Constructors

- [constructor](../wiki/Message#constructor)

### Properties

- [text](../wiki/Message#text)
- [timestamp](../wiki/Message#timestamp)

### Methods

- [fromRaw](../wiki/Message#fromraw)

## Constructors

### constructor

• **new Message**(`text`, `timestamp`): [`Message`](../wiki/Message)

#### Parameters

| Name | Type |
| :------ | :------ |
| `text` | `string` |
| `timestamp` | ``null`` \| `Date` |

#### Returns

[`Message`](../wiki/Message)

#### Defined in

[hinge-wrapper.ts:285](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L285)

## Properties

### text

• **text**: `string`

The text content of the message

#### Defined in

[hinge-wrapper.ts:278](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L278)

___

### timestamp

• **timestamp**: ``null`` \| `Date`

When the message was sent

#### Defined in

[hinge-wrapper.ts:283](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L283)

## Methods

### fromRaw

▸ **fromRaw**(`data`): [`Message`](../wiki/Message)

Builds a Message from raw object data in matches.json

Note that these are only messages sent by the user as
received messages are not downloaded

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`Message`](../wiki/Message)

A built Message object

#### Defined in

[hinge-wrapper.ts:299](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L299)
