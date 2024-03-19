# Class: HingeData

Wrapper class for Hinge Data

Stores a list of Interactions for data analysis and contains
some methods for filtering Interactions.

## Table of contents

### Constructors

- [constructor](HingeData.md#constructor)

### Properties

- [interactions](HingeData.md#interactions)

### Methods

- [getDates](HingeData.md#getdates)
- [getMatches](HingeData.md#getmatches)
- [getReceivedLikes](HingeData.md#getreceivedlikes)
- [getRejections](HingeData.md#getrejections)
- [getSentLikes](HingeData.md#getsentlikes)
- [getSentLikesWithComment](HingeData.md#getsentlikeswithcomment)
- [getSentLikesWithoutComment](HingeData.md#getsentlikeswithoutcomment)
- [totalInteractions](HingeData.md#totalinteractions)

## Constructors

### constructor

• **new HingeData**(`data`): [`HingeData`](HingeData.md)

Set up by converting raw data from matches.json to TS objects

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Imported data from matches.json |

#### Returns

[`HingeData`](HingeData.md)

#### Defined in

hinge-wrapper.ts:18

## Properties

### interactions

• **interactions**: [`Interaction`](Interaction.md)[]

All imported Interactions

#### Defined in

hinge-wrapper.ts:11

## Methods

### getDates

▸ **getDates**(): [`Interaction`](Interaction.md)[]

Gets all interactions with WeMet set to Yes

#### Returns

[`Interaction`](Interaction.md)[]

A list of interactions with WeMet set to Yes

#### Defined in

hinge-wrapper.ts:80

___

### getMatches

▸ **getMatches**(): [`Interaction`](Interaction.md)[]

Gets all matches

#### Returns

[`Interaction`](Interaction.md)[]

A list of interactions with matches

#### Defined in

hinge-wrapper.ts:60

___

### getReceivedLikes

▸ **getReceivedLikes**(): [`Interaction`](Interaction.md)[]

Gets all interactions not initiated by the user

#### Returns

[`Interaction`](Interaction.md)[]

A list of interactions with received likes

#### Defined in

hinge-wrapper.ts:50

___

### getRejections

▸ **getRejections**(): [`Interaction`](Interaction.md)[]

Gets all rejections by the user

#### Returns

[`Interaction`](Interaction.md)[]

A list of interactions with rejections

#### Defined in

hinge-wrapper.ts:70

___

### getSentLikes

▸ **getSentLikes**(): [`Interaction`](Interaction.md)[]

Gets all interactions initiated by the user

#### Returns

[`Interaction`](Interaction.md)[]

A list of interactions with sent likes

#### Defined in

hinge-wrapper.ts:40

___

### getSentLikesWithComment

▸ **getSentLikesWithComment**(): [`Interaction`](Interaction.md)[]

Gets all sent likes with a comment

#### Returns

[`Interaction`](Interaction.md)[]

A list of interactions with likes including a comment

#### Defined in

hinge-wrapper.ts:90

___

### getSentLikesWithoutComment

▸ **getSentLikesWithoutComment**(): [`Interaction`](Interaction.md)[]

Gets all sent likes without a comment

#### Returns

[`Interaction`](Interaction.md)[]

A list of interactions with likes without a comment

#### Defined in

hinge-wrapper.ts:100

___

### totalInteractions

▸ **totalInteractions**(): `number`

Get the total number of interactions

#### Returns

`number`

Number of interactions

#### Defined in

hinge-wrapper.ts:31
