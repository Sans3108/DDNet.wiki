[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / GlobalLeaderboard

# Class: GlobalLeaderboard

[DDNet](../modules/DDNet.md).GlobalLeaderboard

Represents global leaderboard stats.

## Hierarchy

- [`Leaderboard`](DDNet.Leaderboard.md)

  ↳ **`GlobalLeaderboard`**

## Table of contents

### Constructors

- [constructor](DDNet.GlobalLeaderboard.md#constructor)

### Properties

- [completionist](DDNet.GlobalLeaderboard.md#completionist)
- [completionistLastMonth](DDNet.GlobalLeaderboard.md#completionistlastmonth)
- [completionistLastWeek](DDNet.GlobalLeaderboard.md#completionistlastweek)
- [rank](DDNet.GlobalLeaderboard.md#rank)
- [team](DDNet.GlobalLeaderboard.md#team)

## Constructors

### constructor

• **new GlobalLeaderboard**(`data`): [`GlobalLeaderboard`](DDNet.GlobalLeaderboard.md)

Construct a new [GlobalLeaderboard](DDNet.GlobalLeaderboard.md) instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.completionist` | [`Rank`](../interfaces/DDNet.Rank.md) |
| `data.completionistLastMonth` | ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md) |
| `data.completionistLastWeek` | ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md) |
| `data.rank` | ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md) |
| `data.team` | ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md) |

#### Returns

[`GlobalLeaderboard`](DDNet.GlobalLeaderboard.md)

#### Overrides

[Leaderboard](DDNet.Leaderboard.md).[constructor](DDNet.Leaderboard.md#constructor)

#### Defined in

[src/classes/players/GlobalLeaderboard.ts:21](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/GlobalLeaderboard.ts#L21)

## Properties

### completionist

• **completionist**: ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md)

Player completionist ranking for this server.

#### Inherited from

[Leaderboard](DDNet.Leaderboard.md).[completionist](DDNet.Leaderboard.md#completionist)

#### Defined in

[src/classes/players/Leaderboard.ts:10](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Leaderboard.ts#L10)

___

### completionistLastMonth

• **completionistLastMonth**: ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md)

Player rank for last month.

#### Defined in

[src/classes/players/GlobalLeaderboard.ts:11](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/GlobalLeaderboard.ts#L11)

___

### completionistLastWeek

• **completionistLastWeek**: ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md)

Player rank for last week.

#### Defined in

[src/classes/players/GlobalLeaderboard.ts:16](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/GlobalLeaderboard.ts#L16)

___

### rank

• **rank**: ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md)

Player rank for this server.

#### Inherited from

[Leaderboard](DDNet.Leaderboard.md).[rank](DDNet.Leaderboard.md#rank)

#### Defined in

[src/classes/players/Leaderboard.ts:20](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Leaderboard.ts#L20)

___

### team

• **team**: ``null`` \| [`Rank`](../interfaces/DDNet.Rank.md)

Player team rank for this server.

#### Inherited from

[Leaderboard](DDNet.Leaderboard.md).[team](DDNet.Leaderboard.md#team)

#### Defined in

[src/classes/players/Leaderboard.ts:15](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Leaderboard.ts#L15)
