[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / CompletedMapStats

# Class: CompletedMapStats

[DDNet](../modules/DDNet.md).CompletedMapStats

Represents a player's finished map stats.

## Hierarchy

- [`MapStatsBase`](DDNet.MapStatsBase.md)

  ↳ **`CompletedMapStats`**

## Table of contents

### Constructors

- [constructor](DDNet.CompletedMapStats.md#constructor)

### Properties

- [bestTimeSeconds](DDNet.CompletedMapStats.md#besttimeseconds)
- [bestTimeString](DDNet.CompletedMapStats.md#besttimestring)
- [finishCount](DDNet.CompletedMapStats.md#finishcount)
- [firstFinishTimestamp](DDNet.CompletedMapStats.md#firstfinishtimestamp)
- [mapName](DDNet.CompletedMapStats.md#mapname)
- [mapType](DDNet.CompletedMapStats.md#maptype)
- [placement](DDNet.CompletedMapStats.md#placement)
- [points](DDNet.CompletedMapStats.md#points)
- [teamRank](DDNet.CompletedMapStats.md#teamrank)

### Methods

- [toMap](DDNet.CompletedMapStats.md#tomap)

## Constructors

### constructor

• **new CompletedMapStats**(`data`): [`CompletedMapStats`](DDNet.CompletedMapStats.md)

Construct a new [CompletedMapStats](DDNet.CompletedMapStats.md) instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | \{ `mapName`: `string` ; `mapType`: [`Type`](../enums/DDNet.Type.md) ; `pointsReward`: `number`  } & \{ `bestTimeSeconds`: `number` ; `finishCount`: `number` ; `firstFinishTimestamp`: `number` ; `rank`: `number` ; `teamRank?`: `number`  } |

#### Returns

[`CompletedMapStats`](DDNet.CompletedMapStats.md)

#### Overrides

[MapStatsBase](DDNet.MapStatsBase.md).[constructor](DDNet.MapStatsBase.md#constructor)

#### Defined in

[src/classes/players/MapStats.ts:96](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L96)

## Properties

### bestTimeSeconds

• **bestTimeSeconds**: `number`

Best finish time for this map in seconds.

#### Defined in

[src/classes/players/MapStats.ts:74](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L74)

___

### bestTimeString

• **bestTimeString**: `string`

The string formatted best finish time for this map.

**`Example`**

```ts
"03:23"
```

#### Defined in

[src/classes/players/MapStats.ts:81](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L81)

___

### finishCount

• **finishCount**: `number`

The amount of finishes on this map.

#### Defined in

[src/classes/players/MapStats.ts:86](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L86)

___

### firstFinishTimestamp

• **firstFinishTimestamp**: `number`

Timestamp for the first ever finish on this map.

#### Defined in

[src/classes/players/MapStats.ts:69](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L69)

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

### placement

• **placement**: `number`

The placement obtained on this map.

#### Defined in

[src/classes/players/MapStats.ts:64](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L64)

___

### points

• **points**: `number`

The amount of points awarded for completing this map.

#### Inherited from

[MapStatsBase](DDNet.MapStatsBase.md).[points](DDNet.MapStatsBase.md#points)

#### Defined in

[src/classes/players/MapStats.ts:21](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L21)

___

### teamRank

• **teamRank**: ``null`` \| `number`

The team rank obtained on this map.

#### Defined in

[src/classes/players/MapStats.ts:91](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/MapStats.ts#L91)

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
