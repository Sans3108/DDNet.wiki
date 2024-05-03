[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / UncompletedMapStats

# Class: UncompletedMapStats

[DDNet](../modules/DDNet.md).UncompletedMapStats

Represents a player's unfinished map stats.

## Hierarchy

- [`MapStatsBase`](DDNet.MapStatsBase.md)

  ↳ **`UncompletedMapStats`**

## Table of contents

### Constructors

- [constructor](DDNet.UncompletedMapStats.md#constructor)

### Properties

- [finishCount](DDNet.UncompletedMapStats.md#finishcount)
- [mapName](DDNet.UncompletedMapStats.md#mapname)
- [mapType](DDNet.UncompletedMapStats.md#maptype)
- [points](DDNet.UncompletedMapStats.md#points)

### Methods

- [toMap](DDNet.UncompletedMapStats.md#tomap)

## Constructors

### constructor

• **new UncompletedMapStats**(`data`): [`UncompletedMapStats`](DDNet.UncompletedMapStats.md)

Construct a new [UncompletedMapStats](DDNet.UncompletedMapStats.md) instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.mapName` | `string` |
| `data.mapType` | [`Type`](../enums/DDNet.Type.md) |
| `data.pointsReward` | `number` |

#### Returns

[`UncompletedMapStats`](DDNet.UncompletedMapStats.md)

#### Overrides

[MapStatsBase](DDNet.MapStatsBase.md).[constructor](DDNet.MapStatsBase.md#constructor)

#### Defined in

[src/classes/players/MapStats.ts:51](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L51)

## Properties

### finishCount

• **finishCount**: `number`

The amount of finishes on this map.

**`Remarks`**

This will always be 0.

#### Defined in

[src/classes/players/MapStats.ts:46](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L46)

___

### mapName

• **mapName**: `string`

The map name.

#### Inherited from

[MapStatsBase](DDNet.MapStatsBase.md).[mapName](DDNet.MapStatsBase.md#mapname)

#### Defined in

[src/classes/players/MapStats.ts:11](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L11)

___

### mapType

• **mapType**: [`Type`](../enums/DDNet.Type.md)

The server type of this map.

#### Inherited from

[MapStatsBase](DDNet.MapStatsBase.md).[mapType](DDNet.MapStatsBase.md#maptype)

#### Defined in

[src/classes/players/MapStats.ts:16](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L16)

___

### points

• **points**: `number`

The amount of points awarded for completing this map.

#### Inherited from

[MapStatsBase](DDNet.MapStatsBase.md).[points](DDNet.MapStatsBase.md#points)

#### Defined in

[src/classes/players/MapStats.ts:21](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L21)

## Methods

### toMap

▸ **toMap**(): `Promise`\<[`Map`](DDNet.Map.md)\>

Returns a new [Map](DDNet.Map.md) object from the [mapName](DDNet.MapStatsBase.md#mapname) of this finish.

#### Returns

`Promise`\<[`Map`](DDNet.Map.md)\>

#### Inherited from

[MapStatsBase](DDNet.MapStatsBase.md).[toMap](DDNet.MapStatsBase.md#tomap)

#### Defined in

[src/classes/players/MapStats.ts:32](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L32)
