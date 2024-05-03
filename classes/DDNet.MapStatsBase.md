[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / MapStatsBase

# Class: MapStatsBase

[DDNet](../modules/DDNet.md).MapStatsBase

Base class representing a player's map stats.

## Hierarchy

- **`MapStatsBase`**

  ↳ [`UncompletedMapStats`](DDNet.UncompletedMapStats.md)

  ↳ [`CompletedMapStats`](DDNet.CompletedMapStats.md)

## Table of contents

### Constructors

- [constructor](DDNet.MapStatsBase.md#constructor)

### Properties

- [mapName](DDNet.MapStatsBase.md#mapname)
- [mapType](DDNet.MapStatsBase.md#maptype)
- [points](DDNet.MapStatsBase.md#points)

### Methods

- [toMap](DDNet.MapStatsBase.md#tomap)

## Constructors

### constructor

• **new MapStatsBase**(`data`): [`MapStatsBase`](DDNet.MapStatsBase.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.mapName` | `string` |
| `data.mapType` | [`Type`](../enums/DDNet.Type.md) |
| `data.pointsReward` | `number` |

#### Returns

[`MapStatsBase`](DDNet.MapStatsBase.md)

#### Defined in

[src/classes/players/MapStats.ts:23](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L23)

## Properties

### mapName

• **mapName**: `string`

The map name.

#### Defined in

[src/classes/players/MapStats.ts:11](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L11)

___

### mapType

• **mapType**: [`Type`](../enums/DDNet.Type.md)

The server type of this map.

#### Defined in

[src/classes/players/MapStats.ts:16](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L16)

___

### points

• **points**: `number`

The amount of points awarded for completing this map.

#### Defined in

[src/classes/players/MapStats.ts:21](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L21)

## Methods

### toMap

▸ **toMap**(): `Promise`\<[`Map`](DDNet.Map.md)\>

Returns a new [Map](DDNet.Map.md) object from the [mapName](DDNet.MapStatsBase.md#mapname) of this finish.

#### Returns

`Promise`\<[`Map`](DDNet.Map.md)\>

#### Defined in

[src/classes/players/MapStats.ts:32](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L32)
