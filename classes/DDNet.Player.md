[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / Player

# Class: Player

[DDNet](../modules/DDNet.md).Player

Represents a DDNet player.

**`Example`**

```ts
const coolGuy = await Player.new('Sans3108');

console.log(coolGuy.favoriteServer); // "GER"
console.log(coolGuy.globalLeaderboard.completionist.points); // 2727
```

## Table of contents

### Constructors

- [constructor](DDNet.Player.md#constructor)

### Properties

- [#rawData](DDNet.Player.md##rawdata)
- [activity](DDNet.Player.md#activity)
- [allMapStats](DDNet.Player.md#allmapstats)
- [favoritePartners](DDNet.Player.md#favoritepartners)
- [favoriteServer](DDNet.Player.md#favoriteserver)
- [finishes](DDNet.Player.md#finishes)
- [globalLeaderboard](DDNet.Player.md#globalleaderboard)
- [hoursPlayedPast365days](DDNet.Player.md#hoursplayedpast365days)
- [name](DDNet.Player.md#name)
- [serverTypes](DDNet.Player.md#servertypes)
- [totalCompletionistPoints](DDNet.Player.md#totalcompletionistpoints)
- [url](DDNet.Player.md#url)
- [cache](DDNet.Player.md#cache)
- [clearCache](DDNet.Player.md#clearcache)
- [setTTL](DDNet.Player.md#setttl)

### Methods

- [getAllFinishedMapNames](DDNet.Player.md#getallfinishedmapnames)
- [populate](DDNet.Player.md#populate)
- [refresh](DDNet.Player.md#refresh)
- [toString](DDNet.Player.md#tostring)
- [makeRequest](DDNet.Player.md#makerequest)
- [new](DDNet.Player.md#new)
- [parseObject](DDNet.Player.md#parseobject)
- [search](DDNet.Player.md#search)

## Constructors

### constructor

• **new Player**(`rawData`): [`Player`](DDNet.Player.md)

Create a new instance of [Player](DDNet.Player.md) from API data.
Not intended to be used, use [Player.new](DDNet.Player.md#new) instead.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `rawData` | `Object` | The raw data for this player. |
| `rawData.activity` | \{ `date`: `string` ; `hours_played`: `number`  }[] | - |
| `rawData.favorite_partners` | \{ `finishes`: `number` ; `name`: `string`  }[] | - |
| `rawData.favorite_server` | `Object` | - |
| `rawData.favorite_server.server` | `string` | - |
| `rawData.first_finish` | `Object` | - |
| `rawData.first_finish.map` | `string` | - |
| `rawData.first_finish.time` | `number` | - |
| `rawData.first_finish.timestamp` | `number` | - |
| `rawData.hours_played_past_365_days` | `number` | - |
| `rawData.last_finishes` | \{ `country`: `string` ; `map`: `string` ; `time`: `number` ; `timestamp`: `number` ; `type`: `string`  }[] | - |
| `rawData.player` | `string` | - |
| `rawData.points` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } & \{ `total`: `number`  } | - |
| `rawData.points_last_month` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } | - |
| `rawData.points_last_week` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } | - |
| `rawData.rank` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } | - |
| `rawData.team_rank` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } | - |
| `rawData.types` | `Record`\<`string`, \{ `maps`: `Record`\<`string`, \{ `finishes`: ``0`` ; `points`: `number` ; `total_finishes`: `number`  } \| \{ `finishes`: `number` ; `first_finish`: `number` ; `points`: `number` ; `rank`: `number` ; `team_rank?`: `number` ; `time`: `number` ; `total_finishes`: `number`  }\> ; `points`: \{ `points`: `number` ; `rank`: `number` ; `total`: `number`  } \| \{ `rank`: ``null`` ; `total`: `number`  } ; `rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `team_rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  }  }\> | - |

#### Returns

[`Player`](DDNet.Player.md)

#### Defined in

[src/classes/players/Player.ts:115](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L115)

## Properties

### #rawData

• `Private` **#rawData**: `Object`

Raw data for this player.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `activity` | \{ `date`: `string` ; `hours_played`: `number`  }[] |
| `favorite_partners` | \{ `finishes`: `number` ; `name`: `string`  }[] |
| `favorite_server` | \{ `server`: `string`  } |
| `favorite_server.server` | `string` |
| `first_finish` | \{ `map`: `string` ; `time`: `number` ; `timestamp`: `number`  } |
| `first_finish.map` | `string` |
| `first_finish.time` | `number` |
| `first_finish.timestamp` | `number` |
| `hours_played_past_365_days` | `number` |
| `last_finishes` | \{ `country`: `string` ; `map`: `string` ; `time`: `number` ; `timestamp`: `number` ; `type`: `string`  }[] |
| `player` | `string` |
| `points` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } & \{ `total`: `number`  } |
| `points_last_month` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } |
| `points_last_week` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } |
| `rank` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } |
| `team_rank` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } |
| `types` | `Record`\<`string`, \{ `maps`: `Record`\<`string`, \{ `finishes`: ``0`` ; `points`: `number` ; `total_finishes`: `number`  } \| \{ `finishes`: `number` ; `first_finish`: `number` ; `points`: `number` ; `rank`: `number` ; `team_rank?`: `number` ; `time`: `number` ; `total_finishes`: `number`  }\> ; `points`: \{ `points`: `number` ; `rank`: `number` ; `total`: `number`  } \| \{ `rank`: ``null`` ; `total`: `number`  } ; `rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `team_rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  }  }\> |

#### Defined in

[src/classes/players/Player.ts:35](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L35)

___

### activity

• **activity**: [`ActivityEntry`](DDNet.ActivityEntry.md)[]

Daily player activity.

#### Defined in

[src/classes/players/Player.ts:97](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L97)

___

### allMapStats

• **allMapStats**: ([`UncompletedMapStats`](DDNet.UncompletedMapStats.md) \| [`CompletedMapStats`](DDNet.CompletedMapStats.md))[]

All maps stats for this player.

#### Defined in

[src/classes/players/Player.ts:107](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L107)

___

### favoritePartners

• **favoritePartners**: [`Partner`](DDNet.Partner.md)[]

Favorite partners of this player.

#### Defined in

[src/classes/players/Player.ts:87](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L87)

___

### favoriteServer

• **favoriteServer**: [`Region`](../enums/DDNet.Region.md)

The favorite server region of this player.

#### Defined in

[src/classes/players/Player.ts:75](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L75)

___

### finishes

• **finishes**: [`Finishes`](DDNet.Finishes.md)

First and recent finishes for this player.

**`Remarks`**

Does not include rank information for any finishes, values are set to `-1`.

#### Defined in

[src/classes/players/Player.ts:82](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L82)

___

### globalLeaderboard

• **globalLeaderboard**: [`GlobalLeaderboard`](DDNet.GlobalLeaderboard.md)

Global leaderboard stats for this player.

#### Defined in

[src/classes/players/Player.ts:65](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L65)

___

### hoursPlayedPast365days

• **hoursPlayedPast365days**: `number`

Number of hours played in the past 365 days by this player.

#### Defined in

[src/classes/players/Player.ts:102](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L102)

___

### name

• **name**: `string`

The name of this player.

#### Defined in

[src/classes/players/Player.ts:55](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L55)

___

### serverTypes

• **serverTypes**: [`Servers`](DDNet.Servers.md)

Server stats leaderboards for this player.

#### Defined in

[src/classes/players/Player.ts:92](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L92)

___

### totalCompletionistPoints

• **totalCompletionistPoints**: `number`

Total amount of points earnable from first completions across all maps.

#### Defined in

[src/classes/players/Player.ts:70](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L70)

___

### url

• **url**: `string`

The url of this player on ddnet.org

#### Defined in

[src/classes/players/Player.ts:60](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L60)

___

### cache

▪ `Static` `Private` **cache**: [`CacheManager`](DDNet.CacheManager.md)\<`object`\>

Player responses cache. (2h default TTL)

#### Defined in

[src/classes/players/Player.ts:40](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L40)

___

### clearCache

▪ `Static` **clearCache**: () => `Promise`\<`void`\>

Clears the [Player.cache](DDNet.Player.md#cache).

#### Type declaration

▸ (): `Promise`\<`void`\>

##### Returns

`Promise`\<`void`\>

#### Defined in

[src/classes/players/Player.ts:50](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L50)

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

[src/classes/players/Player.ts:45](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L45)

## Methods

### getAllFinishedMapNames

▸ **getAllFinishedMapNames**(`force?`): `Promise`\<\{ `name`: `string` ; `toMap`: () => `Promise`\<[`Map`](DDNet.Map.md)\>  }[]\>

Returns an array of objects containing the names of all finished maps and a function to turn them into proper [Map](DDNet.Map.md) objects.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `force` | `boolean` | `false` | Wether to bypass the cache. |

#### Returns

`Promise`\<\{ `name`: `string` ; `toMap`: () => `Promise`\<[`Map`](DDNet.Map.md)\>  }[]\>

#### Defined in

[src/classes/players/Player.ts:414](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L414)

___

### populate

▸ **populate**(`rawData`): `this`

Populate the object with the raw player data.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `rawData` | `Object` | The raw player data. |
| `rawData.activity` | \{ `date`: `string` ; `hours_played`: `number`  }[] | - |
| `rawData.favorite_partners` | \{ `finishes`: `number` ; `name`: `string`  }[] | - |
| `rawData.favorite_server` | `Object` | - |
| `rawData.favorite_server.server` | `string` | - |
| `rawData.first_finish` | `Object` | - |
| `rawData.first_finish.map` | `string` | - |
| `rawData.first_finish.time` | `number` | - |
| `rawData.first_finish.timestamp` | `number` | - |
| `rawData.hours_played_past_365_days` | `number` | - |
| `rawData.last_finishes` | \{ `country`: `string` ; `map`: `string` ; `time`: `number` ; `timestamp`: `number` ; `type`: `string`  }[] | - |
| `rawData.player` | `string` | - |
| `rawData.points` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } & \{ `total`: `number`  } | - |
| `rawData.points_last_month` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } | - |
| `rawData.points_last_week` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } | - |
| `rawData.rank` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } | - |
| `rawData.team_rank` | \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } | - |
| `rawData.types` | `Record`\<`string`, \{ `maps`: `Record`\<`string`, \{ `finishes`: ``0`` ; `points`: `number` ; `total_finishes`: `number`  } \| \{ `finishes`: `number` ; `first_finish`: `number` ; `points`: `number` ; `rank`: `number` ; `team_rank?`: `number` ; `time`: `number` ; `total_finishes`: `number`  }\> ; `points`: \{ `points`: `number` ; `rank`: `number` ; `total`: `number`  } \| \{ `rank`: ``null`` ; `total`: `number`  } ; `rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `team_rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  }  }\> | - |

#### Returns

`this`

#### Defined in

[src/classes/players/Player.ts:209](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L209)

___

### refresh

▸ **refresh**(): `Promise`\<[`Player`](DDNet.Player.md)\>

Refresh the data for this player.

#### Returns

`Promise`\<[`Player`](DDNet.Player.md)\>

#### Defined in

[src/classes/players/Player.ts:392](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L392)

___

### toString

▸ **toString**(): `string`

Returns the name and url of this player in markdown format.

#### Returns

`string`

#### Defined in

[src/classes/players/Player.ts:407](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L407)

___

### makeRequest

▸ **makeRequest**(`nameOrUrl`, `force?`): `Promise`\<[`DDNetError`](DDNet.DDNetError.md) \| \{ `data`: `object` ; `fromCache`: `boolean`  }\>

Fetch the player data from the API.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `nameOrUrl` | `string` | `undefined` | The name or ddnet.org url of the player. |
| `force` | `boolean` | `false` | Wether to bypass the cache. |

#### Returns

`Promise`\<[`DDNetError`](DDNet.DDNetError.md) \| \{ `data`: `object` ; `fromCache`: `boolean`  }\>

#### Defined in

[src/classes/players/Player.ts:167](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L167)

___

### new

▸ **new**(`nameOrUrl`, `bypassCache?`): `Promise`\<[`Player`](DDNet.Player.md)\>

Fetch, parse and construct a new [Player](DDNet.Player.md) instance.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `nameOrUrl` | `string` | `undefined` | The name or ddnet.org url of this player. |
| `bypassCache` | `boolean` | `false` | Wether to bypass the player data cache. |

#### Returns

`Promise`\<[`Player`](DDNet.Player.md)\>

#### Defined in

[src/classes/players/Player.ts:127](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L127)

___

### parseObject

▸ **parseObject**(`data`): \{ `data`: \{ `activity`: \{ `date`: `string` ; `hours_played`: `number`  }[] ; `favorite_partners`: \{ `finishes`: `number` ; `name`: `string`  }[] ; `favorite_server`: \{ `server`: `string`  } ; `first_finish`: \{ `map`: `string` ; `time`: `number` ; `timestamp`: `number`  } ; `hours_played_past_365_days`: `number` ; `last_finishes`: \{ `country`: `string` ; `map`: `string` ; `time`: `number` ; `timestamp`: `number` ; `type`: `string`  }[] ; `player`: `string` ; `points`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } & \{ `total`: `number`  } ; `points_last_month`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `points_last_week`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `team_rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `types`: `Record`\<`string`, \{ `maps`: `Record`\<`string`, \{ `finishes`: ``0`` ; `points`: `number` ; `total_finishes`: `number`  } \| \{ `finishes`: `number` ; `first_finish`: `number` ; `points`: `number` ; `rank`: `number` ; `team_rank?`: `number` ; `time`: `number` ; `total_finishes`: `number`  }\> ; `points`: \{ `points`: `number` ; `rank`: `number` ; `total`: `number`  } \| \{ `rank`: ``null`` ; `total`: `number`  } ; `rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `team_rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  }  }\>  } ; `success`: ``true``  } \| \{ `error`: [`DDNetError`](DDNet.DDNetError.md) ; `success`: ``false``  }

Parse an object using the player [raw data zod schema](../modules/DDNet.md#_schema_players_json2).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `object` | The object to be parsed. |

#### Returns

\{ `data`: \{ `activity`: \{ `date`: `string` ; `hours_played`: `number`  }[] ; `favorite_partners`: \{ `finishes`: `number` ; `name`: `string`  }[] ; `favorite_server`: \{ `server`: `string`  } ; `first_finish`: \{ `map`: `string` ; `time`: `number` ; `timestamp`: `number`  } ; `hours_played_past_365_days`: `number` ; `last_finishes`: \{ `country`: `string` ; `map`: `string` ; `time`: `number` ; `timestamp`: `number` ; `type`: `string`  }[] ; `player`: `string` ; `points`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } & \{ `total`: `number`  } ; `points_last_month`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `points_last_week`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `team_rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `types`: `Record`\<`string`, \{ `maps`: `Record`\<`string`, \{ `finishes`: ``0`` ; `points`: `number` ; `total_finishes`: `number`  } \| \{ `finishes`: `number` ; `first_finish`: `number` ; `points`: `number` ; `rank`: `number` ; `team_rank?`: `number` ; `time`: `number` ; `total_finishes`: `number`  }\> ; `points`: \{ `points`: `number` ; `rank`: `number` ; `total`: `number`  } \| \{ `rank`: ``null`` ; `total`: `number`  } ; `rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `team_rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  }  }\>  } ; `success`: ``true``  } \| \{ `error`: [`DDNetError`](DDNet.DDNetError.md) ; `success`: ``false``  }

#### Defined in

[src/classes/players/Player.ts:151](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L151)

___

### search

▸ **search**(`value`, `force?`): `Promise`\<``null`` \| \{ `name`: `string` ; `points`: `number` ; `toPlayer`: () => `Promise`\<[`Player`](DDNet.Player.md)\>  }[]\>

Search for a player.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `value` | `string` | `undefined` | The value to search for. |
| `force` | `boolean` | `false` | Wether to bypass the cache. |

#### Returns

`Promise`\<``null`` \| \{ `name`: `string` ; `points`: `number` ; `toPlayer`: () => `Promise`\<[`Player`](DDNet.Player.md)\>  }[]\>

#### Defined in

[src/classes/players/Player.ts:434](https://github.com/Sans3108/DDNet/blob/master/src/classes/players/Player.ts#L434)
