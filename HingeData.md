# Class: HingeData

Wrapper class for Hinge Data

Stores a list of Interactions for data analysis and contains
some methods for filtering Interactions.

## Table of contents

### Constructors

- [constructor](../wiki/HingeData#constructor)

### Properties

- [interactions](../wiki/HingeData#interactions)

### Methods

- [getDates](../wiki/HingeData#getdates)
- [getMatches](../wiki/HingeData#getmatches)
- [getReceivedLikes](../wiki/HingeData#getreceivedlikes)
- [getRejections](../wiki/HingeData#getrejections)
- [getSentLikes](../wiki/HingeData#getsentlikes)
- [getSentLikesWithComment](../wiki/HingeData#getsentlikeswithcomment)
- [getSentLikesWithoutComment](../wiki/HingeData#getsentlikeswithoutcomment)
- [totalInteractions](../wiki/HingeData#totalinteractions)

## Constructors

### constructor

• **new HingeData**(`data`): [`HingeData`](../wiki/HingeData)

Set up by converting raw data from matches.json to TS objects

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Imported data from matches.json |

#### Returns

[`HingeData`](../wiki/HingeData)

#### Defined in

[hinge-wrapper.ts:18](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L18)

## Properties

### interactions

• **interactions**: [`Interaction`](../wiki/Interaction)[]

All imported Interactions

#### Defined in

[hinge-wrapper.ts:11](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L11)

## Methods

### getDates

▸ **getDates**(): [`Interaction`](../wiki/Interaction)[]

Gets all interactions with WeMet set to Yes

#### Returns

[`Interaction`](../wiki/Interaction)[]

A list of interactions with WeMet set to Yes

#### Defined in

[hinge-wrapper.ts:80](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L80)

___

### getMatches

▸ **getMatches**(): [`Interaction`](../wiki/Interaction)[]

Gets all matches

#### Returns

[`Interaction`](../wiki/Interaction)[]

A list of interactions with matches

#### Defined in

[hinge-wrapper.ts:60](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L60)

___

### getReceivedLikes

▸ **getReceivedLikes**(): [`Interaction`](../wiki/Interaction)[]

Gets all interactions not initiated by the user

#### Returns

[`Interaction`](../wiki/Interaction)[]

A list of interactions with received likes

#### Defined in

[hinge-wrapper.ts:50](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L50)

___

### getRejections

▸ **getRejections**(): [`Interaction`](../wiki/Interaction)[]

Gets all rejections by the user

#### Returns

[`Interaction`](../wiki/Interaction)[]

A list of interactions with rejections

#### Defined in

[hinge-wrapper.ts:70](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L70)

___

### getSentLikes

▸ **getSentLikes**(): [`Interaction`](../wiki/Interaction)[]

Gets all interactions initiated by the user

#### Returns

[`Interaction`](../wiki/Interaction)[]

A list of interactions with sent likes

#### Defined in

[hinge-wrapper.ts:40](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L40)

___

### getSentLikesWithComment

▸ **getSentLikesWithComment**(): [`Interaction`](../wiki/Interaction)[]

Gets all sent likes with a comment

#### Returns

[`Interaction`](../wiki/Interaction)[]

A list of interactions with likes including a comment

#### Defined in

[hinge-wrapper.ts:90](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L90)

___

### getSentLikesWithoutComment

▸ **getSentLikesWithoutComment**(): [`Interaction`](../wiki/Interaction)[]

Gets all sent likes without a comment

#### Returns

[`Interaction`](../wiki/Interaction)[]

A list of interactions with likes without a comment

#### Defined in

[hinge-wrapper.ts:100](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L100)

___

### totalInteractions

▸ **totalInteractions**(): `number`

Get the total number of interactions

#### Returns

`number`

Number of interactions

#### Defined in

[hinge-wrapper.ts:31](https://github.com/ikcede/hinge-data-ts-wrapper/blob/9425cce/src/hinge-wrapper.ts#L31)
