[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / Map

# Class: Map

[DDNet](../modules/DDNet.md).Map

Represents a DDNet map.

**`Example`**

```ts
const myFavMap = await Map.new('Kobra 4');

console.log(myFavMap.webPreviewUrl); // "https://ddnet.org/mappreview/?map=Kobra+4"
console.log(myFavMap.difficulty); // 4
console.log(myFavMap.maxFinishes[0]);
// MapMaxFinish {
//   rank: 1,
//   player: 'nameless tee',
//   count: 659,
//   timeSeconds: 1754617.6977539062,
//   timeString: '487:23:37',
//   minTimestamp: 1438545584000,
//   maxTimestamp: 1714287869000
// }
```

## Table of contents

### Constructors

- [constructor](DDNet.Map.md#constructor)

### Properties

- [#rawData](DDNet.Map.md##rawdata)
- [biggestTeam](DDNet.Map.md#biggestteam)
- [difficulty](DDNet.Map.md#difficulty)
- [finishCount](DDNet.Map.md#finishcount)
- [finishersCount](DDNet.Map.md#finisherscount)
- [finishes](DDNet.Map.md#finishes)
- [firstFinishTimestamp](DDNet.Map.md#firstfinishtimestamp)
- [height](DDNet.Map.md#height)
- [lastFinishTimestamp](DDNet.Map.md#lastfinishtimestamp)
- [mappers](DDNet.Map.md#mappers)
- [maxFinishes](DDNet.Map.md#maxfinishes)
- [medianTimeSeconds](DDNet.Map.md#mediantimeseconds)
- [medianTimeString](DDNet.Map.md#mediantimestring)
- [name](DDNet.Map.md#name)
- [points](DDNet.Map.md#points)
- [releasedTimestamp](DDNet.Map.md#releasedtimestamp)
- [teamFinishes](DDNet.Map.md#teamfinishes)
- [thumbnailUrl](DDNet.Map.md#thumbnailurl)
- [tiles](DDNet.Map.md#tiles)
- [type](DDNet.Map.md#type)
- [url](DDNet.Map.md#url)
- [webPreviewUrl](DDNet.Map.md#webpreviewurl)
- [width](DDNet.Map.md#width)
- [cache](DDNet.Map.md#cache)
- [clearCache](DDNet.Map.md#clearcache)
- [setTTL](DDNet.Map.md#setttl)

### Methods

- [populate](DDNet.Map.md#populate)
- [refresh](DDNet.Map.md#refresh)
- [toString](DDNet.Map.md#tostring)
- [makeRequest](DDNet.Map.md#makerequest)
- [new](DDNet.Map.md#new)
- [parseObject](DDNet.Map.md#parseobject)
- [search](DDNet.Map.md#search)

## Constructors

### constructor

• **new Map**(`rawData`): [`Map`](DDNet.Map.md)

Create a new instance of [Map](DDNet.Map.md) from API data.
Not intended to be used, use [Map.new](DDNet.Map.md#new) instead.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `rawData` | `Object` | The raw data for this map. |
| `rawData.biggest_team` | `number` | - |
| `rawData.difficulty` | `number` | - |
| `rawData.finishers?` | `number` | - |
| `rawData.finishes?` | `number` | - |
| `rawData.first_finish?` | `number` | - |
| `rawData.height` | `number` | - |
| `rawData.last_finish?` | `number` | - |
| `rawData.mapper` | `string` | - |
| `rawData.max_finishes` | \{ `max_timestamp`: `number` ; `min_timestamp`: `number` ; `num`: `number` ; `player`: `string` ; `rank`: `number` ; `time`: `number`  }[] | - |
| `rawData.median_time?` | `number` | - |
| `rawData.name` | `string` | - |
| `rawData.points` | `number` | - |
| `rawData.ranks` | \{ `country`: `string` ; `player`: `string` ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] | - |
| `rawData.release?` | `number` | - |
| `rawData.team_ranks` | \{ `country`: `string` ; `players`: `string`[] ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] | - |
| `rawData.thumbnail` | `string` | - |
| `rawData.tiles` | `string`[] | - |
| `rawData.type` | `string` | - |
| `rawData.web_preview` | `string` | - |
| `rawData.website` | `string` | - |
| `rawData.width` | `number` | - |

#### Returns

[`Map`](DDNet.Map.md)

#### Defined in

[src/classes/maps/Map.ts:172](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L172)

## Properties

### #rawData

• `Private` **#rawData**: `Object`

Raw data for this map.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `biggest_team` | `number` |
| `difficulty` | `number` |
| `finishers?` | `number` |
| `finishes?` | `number` |
| `first_finish?` | `number` |
| `height` | `number` |
| `last_finish?` | `number` |
| `mapper` | `string` |
| `max_finishes` | \{ `max_timestamp`: `number` ; `min_timestamp`: `number` ; `num`: `number` ; `player`: `string` ; `rank`: `number` ; `time`: `number`  }[] |
| `median_time?` | `number` |
| `name` | `string` |
| `points` | `number` |
| `ranks` | \{ `country`: `string` ; `player`: `string` ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] |
| `release?` | `number` |
| `team_ranks` | \{ `country`: `string` ; `players`: `string`[] ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] |
| `thumbnail` | `string` |
| `tiles` | `string`[] |
| `type` | `string` |
| `web_preview` | `string` |
| `website` | `string` |
| `width` | `number` |

#### Defined in

[src/classes/maps/Map.ts:38](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L38)

___

### biggestTeam

• **biggestTeam**: `number`

Biggest team to ever finish this map.

#### Defined in

[src/classes/maps/Map.ts:103](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L103)

___

### difficulty

• **difficulty**: `number`

Star difficulty of this map.

#### Defined in

[src/classes/maps/Map.ts:88](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L88)

___

### finishCount

• **finishCount**: `number`

The total amount of times this map has been finished by any player.

#### Defined in

[src/classes/maps/Map.ts:160](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L160)

___

### finishersCount

• **finishersCount**: `number`

The total amount of players that have ever finished this map.

#### Defined in

[src/classes/maps/Map.ts:165](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L165)

___

### finishes

• **finishes**: [`Finish`](DDNet.Finish.md)[]

Ranks for this map.

#### Defined in

[src/classes/maps/Map.ts:128](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L128)

___

### firstFinishTimestamp

• **firstFinishTimestamp**: ``null`` \| `number`

Timestamp for the first recorded finish on this map.

#### Defined in

[src/classes/maps/Map.ts:150](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L150)

___

### height

• **height**: `number`

The height of this map.

#### Defined in

[src/classes/maps/Map.ts:113](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L113)

___

### lastFinishTimestamp

• **lastFinishTimestamp**: ``null`` \| `number`

Timestamp for the last recorded finish on this map.

#### Defined in

[src/classes/maps/Map.ts:155](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L155)

___

### mappers

• **mappers**: [`Mapper`](DDNet.Mapper.md)[]

Authors of this map.

#### Defined in

[src/classes/maps/Map.ts:93](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L93)

___

### maxFinishes

• **maxFinishes**: [`MaxFinish`](DDNet.MaxFinish.md)[]

Top of most amount of finishes on this map.

#### Defined in

[src/classes/maps/Map.ts:133](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L133)

___

### medianTimeSeconds

• **medianTimeSeconds**: `number`

The average finish time of this map in seconds.

#### Defined in

[src/classes/maps/Map.ts:138](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L138)

___

### medianTimeString

• **medianTimeString**: `string`

String formatted average finish time.

**`Example`**

```ts
"03:23"
```

#### Defined in

[src/classes/maps/Map.ts:145](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L145)

___

### name

• **name**: `string`

The name of this map.

#### Defined in

[src/classes/maps/Map.ts:58](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L58)

___

### points

• **points**: `number`

Amount of points awarded for completing this map.

#### Defined in

[src/classes/maps/Map.ts:83](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L83)

___

### releasedTimestamp

• **releasedTimestamp**: ``null`` \| `number`

Release timestamp of this map.

#### Defined in

[src/classes/maps/Map.ts:98](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L98)

___

### teamFinishes

• **teamFinishes**: [`Finish`](DDNet.Finish.md)[]

Team finishes for this map.

#### Defined in

[src/classes/maps/Map.ts:123](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L123)

___

### thumbnailUrl

• **thumbnailUrl**: `string`

The direct url of this map's thumbnail image.

#### Defined in

[src/classes/maps/Map.ts:68](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L68)

___

### tiles

• **tiles**: [`Tile`](../enums/DDNet.Tile.md)[]

Array of tiles used in this map.

#### Defined in

[src/classes/maps/Map.ts:118](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L118)

___

### type

• **type**: [`Type`](../enums/DDNet.Type.md)

The type of this map.

#### Defined in

[src/classes/maps/Map.ts:78](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L78)

___

### url

• **url**: `string`

The url of this map on ddnet.org

#### Defined in

[src/classes/maps/Map.ts:63](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L63)

___

### webPreviewUrl

• **webPreviewUrl**: `string`

The url to the interactive web preview of this map.

#### Defined in

[src/classes/maps/Map.ts:73](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L73)

___

### width

• **width**: `number`

The width of this map.

#### Defined in

[src/classes/maps/Map.ts:108](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L108)

___

### cache

▪ `Static` `Private` **cache**: [`CacheManager`](DDNet.CacheManager.md)\<`object`\>

Map responses cache. (8h default TTL)

#### Defined in

[src/classes/maps/Map.ts:43](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L43)

___

### clearCache

▪ `Static` **clearCache**: () => `Promise`\<`void`\>

Clears the [Map.cache](DDNet.Map.md#cache).

#### Type declaration

▸ (): `Promise`\<`void`\>

##### Returns

`Promise`\<`void`\>

#### Defined in

[src/classes/maps/Map.ts:53](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L53)

___

### setTTL

▪ `Static` **setTTL**: (`ttlMS?`: `number`) => `void`

Sets the TTL (Time-To-Live) for objects in cache.

#### Type declaration

▸ (`ttlMS?`): `void`

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ttlMS?` | `number` | If provided, sets the [CacheManager.ttl](DDNet.CacheManager.md#ttl) to this value, otherwise uses the default value. |

##### Returns

`void`

#### Defined in

[src/classes/maps/Map.ts:48](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L48)

## Methods

### populate

▸ **populate**(`rawData`): `this`

Populate the object with the raw map data.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `rawData` | `Object` | The raw map data. |
| `rawData.biggest_team` | `number` | - |
| `rawData.difficulty` | `number` | - |
| `rawData.finishers?` | `number` | - |
| `rawData.finishes?` | `number` | - |
| `rawData.first_finish?` | `number` | - |
| `rawData.height` | `number` | - |
| `rawData.last_finish?` | `number` | - |
| `rawData.mapper` | `string` | - |
| `rawData.max_finishes` | \{ `max_timestamp`: `number` ; `min_timestamp`: `number` ; `num`: `number` ; `player`: `string` ; `rank`: `number` ; `time`: `number`  }[] | - |
| `rawData.median_time?` | `number` | - |
| `rawData.name` | `string` | - |
| `rawData.points` | `number` | - |
| `rawData.ranks` | \{ `country`: `string` ; `player`: `string` ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] | - |
| `rawData.release?` | `number` | - |
| `rawData.team_ranks` | \{ `country`: `string` ; `players`: `string`[] ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] | - |
| `rawData.thumbnail` | `string` | - |
| `rawData.tiles` | `string`[] | - |
| `rawData.type` | `string` | - |
| `rawData.web_preview` | `string` | - |
| `rawData.website` | `string` | - |
| `rawData.width` | `number` | - |

#### Returns

`this`

#### Defined in

[src/classes/maps/Map.ts:266](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L266)

___

### refresh

▸ **refresh**(): `Promise`\<[`Map`](DDNet.Map.md)\>

Refresh the data for this map.

#### Returns

`Promise`\<[`Map`](DDNet.Map.md)\>

#### Defined in

[src/classes/maps/Map.ts:336](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L336)

___

### toString

▸ **toString**(): `string`

Returns the name and url of this map in markdown format.

#### Returns

`string`

#### Defined in

[src/classes/maps/Map.ts:351](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L351)

___

### makeRequest

▸ **makeRequest**(`nameOrUrl`, `force?`): `Promise`\<[`DDNetError`](DDNet.DDNetError.md) \| \{ `data`: `object` ; `fromCache`: `boolean`  }\>

Fetch the map data from the API.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `nameOrUrl` | `string` | `undefined` | The name or url of the map. |
| `force` | `boolean` | `false` | Wether to bypass the cache. |

#### Returns

`Promise`\<[`DDNetError`](DDNet.DDNetError.md) \| \{ `data`: `object` ; `fromCache`: `boolean`  }\>

#### Defined in

[src/classes/maps/Map.ts:224](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L224)

___

### new

▸ **new**(`nameOrUrl`, `bypassCache?`): `Promise`\<[`Map`](DDNet.Map.md)\>

Fetch, parse and construct a new [Map](DDNet.Map.md) instance.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `nameOrUrl` | `string` | `undefined` | The name or ddnet.org url of this map. |
| `bypassCache` | `boolean` | `false` | Wether to bypass the map data cache. |

#### Returns

`Promise`\<[`Map`](DDNet.Map.md)\>

#### Defined in

[src/classes/maps/Map.ts:184](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L184)

___

### parseObject

▸ **parseObject**(`data`): \{ `data`: \{ `biggest_team`: `number` ; `difficulty`: `number` ; `finishers?`: `number` ; `finishes?`: `number` ; `first_finish?`: `number` ; `height`: `number` ; `last_finish?`: `number` ; `mapper`: `string` ; `max_finishes`: \{ `max_timestamp`: `number` ; `min_timestamp`: `number` ; `num`: `number` ; `player`: `string` ; `rank`: `number` ; `time`: `number`  }[] ; `median_time?`: `number` ; `name`: `string` ; `points`: `number` ; `ranks`: \{ `country`: `string` ; `player`: `string` ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] ; `release?`: `number` ; `team_ranks`: \{ `country`: `string` ; `players`: `string`[] ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] ; `thumbnail`: `string` ; `tiles`: `string`[] ; `type`: `string` ; `web_preview`: `string` ; `website`: `string` ; `width`: `number`  } ; `success`: ``true``  } \| \{ `error`: [`DDNetError`](DDNet.DDNetError.md) ; `success`: ``false``  }

Parse an object using the [map raw data zod schema](../modules/DDNet.md#_schema_maps_json).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `object` | The object to be parsed. |

#### Returns

\{ `data`: \{ `biggest_team`: `number` ; `difficulty`: `number` ; `finishers?`: `number` ; `finishes?`: `number` ; `first_finish?`: `number` ; `height`: `number` ; `last_finish?`: `number` ; `mapper`: `string` ; `max_finishes`: \{ `max_timestamp`: `number` ; `min_timestamp`: `number` ; `num`: `number` ; `player`: `string` ; `rank`: `number` ; `time`: `number`  }[] ; `median_time?`: `number` ; `name`: `string` ; `points`: `number` ; `ranks`: \{ `country`: `string` ; `player`: `string` ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] ; `release?`: `number` ; `team_ranks`: \{ `country`: `string` ; `players`: `string`[] ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] ; `thumbnail`: `string` ; `tiles`: `string`[] ; `type`: `string` ; `web_preview`: `string` ; `website`: `string` ; `width`: `number`  } ; `success`: ``true``  } \| \{ `error`: [`DDNetError`](DDNet.DDNetError.md) ; `success`: ``false``  }

#### Defined in

[src/classes/maps/Map.ts:208](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L208)

___

### search

▸ **search**(`value`, `force?`): `Promise`\<``null`` \| \{ `mappers`: \{ `name`: `string` ; `toMapper`: () => [`Mapper`](DDNet.Mapper.md) ; `toPlayer`: () => `Promise`\<[`Player`](DDNet.Player.md)\>  }[] ; `name`: `string` ; `toMap`: () => `Promise`\<[`Map`](DDNet.Map.md)\> ; `type`: [`Type`](../enums/DDNet.Type.md)  }[]\>

Search for a map.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `value` | `string` | `undefined` | The value to search for. |
| `force` | `boolean` | `false` | Wether to bypass the cache. |

#### Returns

`Promise`\<``null`` \| \{ `mappers`: \{ `name`: `string` ; `toMapper`: () => [`Mapper`](DDNet.Mapper.md) ; `toPlayer`: () => `Promise`\<[`Player`](DDNet.Player.md)\>  }[] ; `name`: `string` ; `toMap`: () => `Promise`\<[`Map`](DDNet.Map.md)\> ; `type`: [`Type`](../enums/DDNet.Type.md)  }[]\>

#### Defined in

[src/classes/maps/Map.ts:358](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Map.ts#L358)
