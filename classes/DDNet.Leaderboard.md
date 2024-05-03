[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / Leaderboard

# Class: Leaderboard

[DDNet](../modules/DDNet.md).Leaderboard

Represents server leaderboard stats.

## Hierarchy

- **`Leaderboard`**

  ↳ [`GlobalLeaderboard`](DDNet.GlobalLeaderboard.md)

## Table of contents

### Constructors

- [constructor](DDNet.Leaderboard.md#constructor)

### Properties

- [completionist](DDNet.Leaderboard.md#completionist)
- [rank](DDNet.Leaderboard.md#rank)
- [team](DDNet.Leaderboard.md#team)

## Constructors

### constructor

• **new Leaderboard**(`data`): [`Leaderboard`](DDNet.Leaderboard.md)

Construct a new [Leaderboard](DDNet.Leaderboard.md) instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.completionist` | ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md) |
| `data.rank` | ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md) |
| `data.team` | ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md) |

#### Returns

[`Leaderboard`](DDNet.Leaderboard.md)

#### Defined in

[src/classes/players/Leaderboard.ts:25](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Leaderboard.ts#L25)

## Properties

### completionist

• **completionist**: ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md)

Player completionist ranking for this server.

#### Defined in

[src/classes/players/Leaderboard.ts:10](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Leaderboard.ts#L10)

___

### rank

• **rank**: ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md)

Player rank for this server.

#### Defined in

[src/classes/players/Leaderboard.ts:20](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Leaderboard.ts#L20)

___

### team

• **team**: ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md)

Player team rank for this server.

#### Defined in

[src/classes/players/Leaderboard.ts:15](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Leaderboard.ts#L15)
