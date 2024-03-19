# Class: WeMet

Wrapper class for WeMet object

## Table of contents

### Constructors

- [constructor](../wiki/WeMet#constructor)

### Properties

- [didMeet](../wiki/WeMet#didmeet)
- [timestamp](../wiki/WeMet#timestamp)

### Methods

- [fromRaw](../wiki/WeMet#fromraw)

## Constructors

### constructor

• **new WeMet**(`didMeet`, `timestamp`): [`WeMet`](../wiki/WeMet)

#### Parameters

| Name | Type |
| :------ | :------ |
| `didMeet` | `string` |
| `timestamp` | ``null`` \| `Date` |

#### Returns

[`WeMet`](../wiki/WeMet)

#### Defined in

[hinge-wrapper.ts:322](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L322)

## Properties

### didMeet

• **didMeet**: `string`

Value for WeMet (can be 'Yes', 'No', or 'Not Yet')

#### Defined in

[hinge-wrapper.ts:315](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L315)

___

### timestamp

• **timestamp**: ``null`` \| `Date`

Timestamp of user setting the WeMet value

#### Defined in

[hinge-wrapper.ts:320](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L320)

## Methods

### fromRaw

▸ **fromRaw**(`data`): [`WeMet`](../wiki/WeMet)

Builds a WeMet object from raw object data in matches.json

These are based on the user's input

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`WeMet`](../wiki/WeMet)

A built WeMet object

#### Defined in

[hinge-wrapper.ts:335](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L335)
