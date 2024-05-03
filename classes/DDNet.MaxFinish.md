[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / MaxFinish

# Class: MaxFinish

[DDNet](../modules/DDNet.md).MaxFinish

Represents a player's highest amount of finishes on a map.

## Table of contents

### Constructors

- [constructor](DDNet.MaxFinish.md#constructor)

### Properties

- [count](DDNet.MaxFinish.md#count)
- [maxTimestamp](DDNet.MaxFinish.md#maxtimestamp)
- [minTimestamp](DDNet.MaxFinish.md#mintimestamp)
- [player](DDNet.MaxFinish.md#player)
- [rank](DDNet.MaxFinish.md#rank)
- [timeSeconds](DDNet.MaxFinish.md#timeseconds)
- [timeString](DDNet.MaxFinish.md#timestring)

### Methods

- [toPlayer](DDNet.MaxFinish.md#toplayer)

## Constructors

### constructor

• **new MaxFinish**(`data`): [`MaxFinish`](DDNet.MaxFinish.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.count` | `number` |
| `data.maxTimestamp` | `number` |
| `data.minTimestamp` | `number` |
| `data.player` | `string` |
| `data.rank` | `number` |
| `data.time` | `number` |

#### Returns

[`MaxFinish`](DDNet.MaxFinish.md)

#### Defined in

[src/classes/maps/MaxFinish.ts:45](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/MaxFinish.ts#L45)

## Properties

### count

• **count**: `number`

The amount of times this map has been finished by the player.

#### Defined in

[src/classes/maps/MaxFinish.ts:21](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/MaxFinish.ts#L21)

___

### maxTimestamp

• **maxTimestamp**: `number`

Could be the timestamp of the last time this map was finished.

**`Note`**

I haven't figured out what minTimestamp is supposed to represent.

#### Defined in

[src/classes/maps/MaxFinish.ts:43](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/MaxFinish.ts#L43)

___

### minTimestamp

• **minTimestamp**: `number`

Could be the timestamp of the first time this map was finished.

**`Note`**

I haven't figured out what minTimestamp is supposed to represent.

#### Defined in

[src/classes/maps/MaxFinish.ts:37](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/MaxFinish.ts#L37)

___

### player

• **player**: `string`

The name of the player which achieved this rank.

#### Defined in

[src/classes/maps/MaxFinish.ts:16](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/MaxFinish.ts#L16)

___

### rank

• **rank**: `number`

The obtained rank.

#### Defined in

[src/classes/maps/MaxFinish.ts:11](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/MaxFinish.ts#L11)

___

### timeSeconds

• **timeSeconds**: `number`

Total time from all runs in seconds.

#### Defined in

[src/classes/maps/MaxFinish.ts:26](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/MaxFinish.ts#L26)

___

### timeString

• **timeString**: `string`

Total time from all runs in DDNet time string format. (ex. 02:47:23)

#### Defined in

[src/classes/maps/MaxFinish.ts:31](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/MaxFinish.ts#L31)

## Methods

### toPlayer

▸ **toPlayer**(): `Promise`\<[`Player`](DDNet.Player.md)\>

Returns a new [Player](DDNet.Player.md) object from this rank.

#### Returns

`Promise`\<[`Player`](DDNet.Player.md)\>

#### Defined in

[src/classes/maps/MaxFinish.ts:58](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/MaxFinish.ts#L58)
