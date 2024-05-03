[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / RecentFinish

# Class: RecentFinish

[DDNet](../modules/DDNet.md).RecentFinish

Represents a player recent finish.

## Hierarchy

- [`Finish`](DDNet.Finish.md)

  ↳ **`RecentFinish`**

## Table of contents

### Constructors

- [constructor](DDNet.RecentFinish.md#constructor)

### Properties

- [mapName](DDNet.RecentFinish.md#mapname)
- [mapType](DDNet.RecentFinish.md#maptype)
- [players](DDNet.RecentFinish.md#players)
- [rank](DDNet.RecentFinish.md#rank)
- [region](DDNet.RecentFinish.md#region)
- [timeSeconds](DDNet.RecentFinish.md#timeseconds)
- [timeString](DDNet.RecentFinish.md#timestring)
- [timestamp](DDNet.RecentFinish.md#timestamp)

### Methods

- [toMap](DDNet.RecentFinish.md#tomap)

## Constructors

### constructor

• **new RecentFinish**(`data`): [`RecentFinish`](DDNet.RecentFinish.md)

Construct a new [RecentFinish](DDNet.RecentFinish.md) instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | \{ `mapName`: `string` ; `players`: `string`[] ; `rank`: [`Rank`](../interfaces/DDNet.Rank.md) ; `region`: [`Region`](../enums/DDNet.Region.md) ; `timeSeconds`: `number` ; `timestamp`: `number`  } & \{ `mapType`: [`Type`](../enums/DDNet.Type.md)  } |

#### Returns

[`RecentFinish`](DDNet.RecentFinish.md)

#### Overrides

[Finish](DDNet.Finish.md).[constructor](DDNet.Finish.md#constructor)

#### Defined in

[src/classes/other/Finish.ts:83](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L83)

## Properties

### mapName

• **mapName**: `string`

The name of the finished map.

#### Inherited from

[Finish](DDNet.Finish.md).[mapName](DDNet.Finish.md#mapname)

#### Defined in

[src/classes/other/Finish.ts:18](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L18)

___

### mapType

• **mapType**: [`Type`](../enums/DDNet.Type.md)

The type of the map.

#### Defined in

[src/classes/other/Finish.ts:78](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L78)

___

### players

• **players**: \{ `name`: `string` ; `toPlayer`: () => `Promise`\<[`Player`](DDNet.Player.md)\>  }[]

The finish player(s).

#### Inherited from

[Finish](DDNet.Finish.md).[players](DDNet.Finish.md#players)

#### Defined in

[src/classes/other/Finish.ts:45](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L45)

___

### rank

• **rank**: [`Rank`](../interfaces/DDNet.Rank.md)

The rank obtained.

#### Inherited from

[Finish](DDNet.Finish.md).[rank](DDNet.Finish.md#rank)

#### Defined in

[src/classes/other/Finish.ts:35](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L35)

___

### region

• **region**: [`Region`](../enums/DDNet.Region.md)

The region of this finish.

#### Inherited from

[Finish](DDNet.Finish.md).[region](DDNet.Finish.md#region)

#### Defined in

[src/classes/other/Finish.ts:40](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L40)

___

### timeSeconds

• **timeSeconds**: `number`

The time of this finish in seconds.

#### Inherited from

[Finish](DDNet.Finish.md).[timeSeconds](DDNet.Finish.md#timeseconds)

#### Defined in

[src/classes/other/Finish.ts:23](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L23)

___

### timeString

• **timeString**: `string`

The string formatted time of this finish.

**`Example`**

```ts
"03:23"
```

#### Inherited from

[Finish](DDNet.Finish.md).[timeString](DDNet.Finish.md#timestring)

#### Defined in

[src/classes/other/Finish.ts:30](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L30)

___

### timestamp

• **timestamp**: `number`

The timestamp of this finish.

#### Inherited from

[Finish](DDNet.Finish.md).[timestamp](DDNet.Finish.md#timestamp)

#### Defined in

[src/classes/other/Finish.ts:13](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L13)

## Methods

### toMap

▸ **toMap**(): `Promise`\<[`Map`](DDNet.Map.md)\>

Returns a new [Map](DDNet.Map.md) object from the [mapName](DDNet.Finish.md#mapname) of this finish.

#### Returns

`Promise`\<[`Map`](DDNet.Map.md)\>

#### Inherited from

[Finish](DDNet.Finish.md).[toMap](DDNet.Finish.md#tomap)

#### Defined in

[src/classes/other/Finish.ts:66](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L66)
