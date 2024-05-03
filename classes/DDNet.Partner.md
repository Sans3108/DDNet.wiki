[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / Partner

# Class: Partner

[DDNet](../modules/DDNet.md).Partner

Represents a player's partner.

## Table of contents

### Constructors

- [constructor](DDNet.Partner.md#constructor)

### Properties

- [finishes](DDNet.Partner.md#finishes)
- [name](DDNet.Partner.md#name)

### Methods

- [toPlayer](DDNet.Partner.md#toplayer)

## Constructors

### constructor

• **new Partner**(`data`): [`Partner`](DDNet.Partner.md)

Construct a new [Partner](DDNet.Partner.md) instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.finishes` | `number` |
| `data.name` | `string` |

#### Returns

[`Partner`](DDNet.Partner.md)

#### Defined in

[src/classes/players/Partner.ts:20](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Partner.ts#L20)

## Properties

### finishes

• **finishes**: `number`

The amount of finishes the player and this partner share.

#### Defined in

[src/classes/players/Partner.ts:15](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Partner.ts#L15)

___

### name

• **name**: `string`

The name of this partner.

#### Defined in

[src/classes/players/Partner.ts:10](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Partner.ts#L10)

## Methods

### toPlayer

▸ **toPlayer**(): `Promise`\<[`Player`](DDNet.Player.md)\>

Returns a new [Player](DDNet.Player.md) object from the [name](DDNet.Partner.md#name) of this partner.

#### Returns

`Promise`\<[`Player`](DDNet.Player.md)\>

#### Defined in

[src/classes/players/Partner.ts:28](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Partner.ts#L28)
