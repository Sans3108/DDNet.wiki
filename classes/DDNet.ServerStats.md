[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / ServerStats

# Class: ServerStats

[DDNet](../modules/DDNet.md).ServerStats

Represents player server stats.

## Table of contents

### Constructors

- [constructor](DDNet.ServerStats.md#constructor)

### Properties

- [leaderboard](DDNet.ServerStats.md#leaderboard)
- [maps](DDNet.ServerStats.md#maps)
- [name](DDNet.ServerStats.md#name)
- [totalCompletionistPoints](DDNet.ServerStats.md#totalcompletionistpoints)

## Constructors

### constructor

• **new ServerStats**(`data`): [`ServerStats`](DDNet.ServerStats.md)

Construct a new [ServerStats](DDNet.ServerStats.md) instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.leaderboard` | [`Leaderboard`](DDNet.Leaderboard.md) |
| `data.maps` | ([`UncompletedMapStats`](DDNet.UncompletedMapStats.md) \| [`CompletedMapStats`](DDNet.CompletedMapStats.md))[] |
| `data.name` | [`Type`](../enums/DDNet.Type.md) |
| `data.totalCompletionistPoints` | `number` |

#### Returns

[`ServerStats`](DDNet.ServerStats.md)

#### Defined in

[src/classes/players/ServerStats.ts:32](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/ServerStats.ts#L32)

## Properties

### leaderboard

• **leaderboard**: [`Leaderboard`](DDNet.Leaderboard.md)

Player leaderboard stats for this server.

#### Defined in

[src/classes/players/ServerStats.ts:17](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/ServerStats.ts#L17)

___

### maps

• **maps**: ([`UncompletedMapStats`](DDNet.UncompletedMapStats.md) \| [`CompletedMapStats`](DDNet.CompletedMapStats.md))[]

Player map stats for this server.

#### Defined in

[src/classes/players/ServerStats.ts:27](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/ServerStats.ts#L27)

___

### name

• **name**: [`Type`](../enums/DDNet.Type.md)

The name of this server.

#### Defined in

[src/classes/players/ServerStats.ts:12](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/ServerStats.ts#L12)

___

### totalCompletionistPoints

• **totalCompletionistPoints**: `number`

Total points obtainable across all maps on this server.

#### Defined in

[src/classes/players/ServerStats.ts:22](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/ServerStats.ts#L22)
