[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / Finish

# Class: Finish

[DDNet](../modules/DDNet.md).Finish

Represents a finish.

## Hierarchy

- **`Finish`**

  ↳ [`RecentFinish`](DDNet.RecentFinish.md)

## Table of contents

### Constructors

- [constructor](DDNet.Finish.md#constructor)

### Properties

- [mapName](DDNet.Finish.md#mapname)
- [players](DDNet.Finish.md#players)
- [rank](DDNet.Finish.md#rank)
- [region](DDNet.Finish.md#region)
- [timeSeconds](DDNet.Finish.md#timeseconds)
- [timeString](DDNet.Finish.md#timestring)
- [timestamp](DDNet.Finish.md#timestamp)

### Methods

- [toMap](DDNet.Finish.md#tomap)

## Constructors

### constructor

• **new Finish**(`data`): [`Finish`](DDNet.Finish.md)

Construct a new [Finish](DDNet.Finish.md) instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.mapName` | `string` |
| `data.players` | `string`[] |
| `data.rank` | [`Rank`](../interfaces/DDNet.Rank.md) |
| `data.region` | [`Region`](../enums/DDNet.Region.md) |
| `data.timeSeconds` | `number` |
| `data.timestamp` | `number` |

#### Returns

[`Finish`](DDNet.Finish.md)

#### Defined in

[src/classes/other/Finish.ts:50](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L50)

## Properties

### mapName

• **mapName**: `string`

The name of the finished map.

#### Defined in

[src/classes/other/Finish.ts:18](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L18)

___

### players

• **players**: \{ `name`: `string` ; `toPlayer`: () => `Promise`\<[`Player`](DDNet.Player.md)\>  }[]

The finish player(s).

#### Defined in

[src/classes/other/Finish.ts:45](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L45)

___

### rank

• **rank**: [`Rank`](../interfaces/DDNet.Rank.md)

The rank obtained.

#### Defined in

[src/classes/other/Finish.ts:35](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L35)

___

### region

• **region**: [`Region`](../enums/DDNet.Region.md)

The region of this finish.

#### Defined in

[src/classes/other/Finish.ts:40](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L40)

___

### timeSeconds

• **timeSeconds**: `number`

The time of this finish in seconds.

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

#### Defined in

[src/classes/other/Finish.ts:30](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L30)

___

### timestamp

• **timestamp**: `number`

The timestamp of this finish.

#### Defined in

[src/classes/other/Finish.ts:13](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L13)

## Methods

### toMap

▸ **toMap**(): `Promise`\<[`Map`](DDNet.Map.md)\>

Returns a new [Map](DDNet.Map.md) object from the [mapName](DDNet.Finish.md#mapname) of this finish.

#### Returns

`Promise`\<[`Map`](DDNet.Map.md)\>

#### Defined in

[src/classes/other/Finish.ts:66](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Finish.ts#L66)
