[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / Release

# Class: Release

[DDNet](../modules/DDNet.md).Release

Represents a map release.

## Table of contents

### Constructors

- [constructor](DDNet.Release.md#constructor)

### Properties

- [difficulty](DDNet.Release.md#difficulty)
- [height](DDNet.Release.md#height)
- [mappers](DDNet.Release.md#mappers)
- [name](DDNet.Release.md#name)
- [points](DDNet.Release.md#points)
- [releasedTimestamp](DDNet.Release.md#releasedtimestamp)
- [thumbnailUrl](DDNet.Release.md#thumbnailurl)
- [tiles](DDNet.Release.md#tiles)
- [type](DDNet.Release.md#type)
- [url](DDNet.Release.md#url)
- [webPreviewUrl](DDNet.Release.md#webpreviewurl)
- [width](DDNet.Release.md#width)

### Methods

- [toMap](DDNet.Release.md#tomap)

## Constructors

### constructor

• **new Release**(`data`): [`Release`](DDNet.Release.md)

Construct a new [Release](DDNet.Release.md) instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.difficulty` | `number` |
| `data.height` | `number` |
| `data.mapper` | `string` |
| `data.name` | `string` |
| `data.points` | `number` |
| `data.releaseTimestamp` | `number` |
| `data.thumbnail` | `string` |
| `data.tiles` | `string`[] |
| `data.type` | `string` |
| `data.web_preview` | `string` |
| `data.website` | `string` |
| `data.width` | `number` |

#### Returns

[`Release`](DDNet.Release.md)

#### Defined in

[src/classes/other/Release.ts:72](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L72)

## Properties

### difficulty

• **difficulty**: `number`

Star difficulty of this map.

#### Defined in

[src/classes/other/Release.ts:42](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L42)

___

### height

• **height**: `number`

The height of this map.

#### Defined in

[src/classes/other/Release.ts:62](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L62)

___

### mappers

• **mappers**: [`Mapper`](DDNet.Mapper.md)[]

Authors of this map.

#### Defined in

[src/classes/other/Release.ts:47](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L47)

___

### name

• **name**: `string`

The name of this map.

#### Defined in

[src/classes/other/Release.ts:12](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L12)

___

### points

• **points**: `number`

Amount of points awarded for completing this map.

#### Defined in

[src/classes/other/Release.ts:37](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L37)

___

### releasedTimestamp

• **releasedTimestamp**: ``null`` \| `number`

Release timestamp of this map.

#### Defined in

[src/classes/other/Release.ts:52](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L52)

___

### thumbnailUrl

• **thumbnailUrl**: `string`

The direct url of this map's thumbnail image.

#### Defined in

[src/classes/other/Release.ts:27](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L27)

___

### tiles

• **tiles**: [`Tile`](../enums/DDNet.Tile.md)[]

Array of tiles used in this map.

#### Defined in

[src/classes/other/Release.ts:67](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L67)

___

### type

• **type**: [`Type`](../enums/DDNet.Type.md)

The type of this map.

#### Defined in

[src/classes/other/Release.ts:17](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L17)

___

### url

• **url**: `string`

The url of this map on ddnet.org

#### Defined in

[src/classes/other/Release.ts:22](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L22)

___

### webPreviewUrl

• **webPreviewUrl**: `string`

The url to the interactive web preview of this map.

#### Defined in

[src/classes/other/Release.ts:32](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L32)

___

### width

• **width**: `number`

The width of this map.

#### Defined in

[src/classes/other/Release.ts:57](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L57)

## Methods

### toMap

▸ **toMap**(): `Promise`\<[`Map`](DDNet.Map.md)\>

Returns a new [Map](DDNet.Map.md) object from the [name](DDNet.Release.md#name) of this release.

#### Returns

`Promise`\<[`Map`](DDNet.Map.md)\>

#### Defined in

[src/classes/other/Release.ts:94](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Release.ts#L94)
