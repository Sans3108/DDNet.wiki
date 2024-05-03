[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / Finishes

# Class: Finishes

[DDNet](../modules/DDNet.md).Finishes

Wrapper class for a player's first and recent finishes.

## Table of contents

### Constructors

- [constructor](DDNet.Finishes.md#constructor)

### Properties

- [first](DDNet.Finishes.md#first)
- [recent](DDNet.Finishes.md#recent)

## Constructors

### constructor

• **new Finishes**(`data`): [`Finishes`](DDNet.Finishes.md)

Construct a new [Finishes](DDNet.Finishes.md) instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.first` | [`Finish`](DDNet.Finish.md) |
| `data.recent` | [`RecentFinish`](DDNet.RecentFinish.md)[] |

#### Returns

[`Finishes`](DDNet.Finishes.md)

#### Defined in

[src/classes/players/Finishes.ts:20](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Finishes.ts#L20)

## Properties

### first

• **first**: [`Finish`](DDNet.Finish.md)

The very first finish of this player.

#### Defined in

[src/classes/players/Finishes.ts:10](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Finishes.ts#L10)

___

### recent

• **recent**: [`RecentFinish`](DDNet.RecentFinish.md)[]

The most recent finishes of this player.

#### Defined in

[src/classes/players/Finishes.ts:15](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Finishes.ts#L15)
