[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / Releases

# Class: Releases

[DDNet](../modules/DDNet.md).Releases

Represents DDNet map releases.

## Table of contents

### Constructors

- [constructor](DDNet.Releases.md#constructor)

### Properties

- [#rawData](DDNet.Releases.md##rawdata)
- [maps](DDNet.Releases.md#maps)
- [cache](DDNet.Releases.md#cache)
- [ttl](DDNet.Releases.md#ttl)

### Methods

- [getServer](DDNet.Releases.md#getserver)
- [populate](DDNet.Releases.md#populate)
- [refresh](DDNet.Releases.md#refresh)
- [clearCache](DDNet.Releases.md#clearcache)
- [makeRequest](DDNet.Releases.md#makerequest)
- [new](DDNet.Releases.md#new)
- [parseObject](DDNet.Releases.md#parseobject)

## Constructors

### constructor

• **new Releases**(`rawData`): [`Releases`](DDNet.Releases.md)

Create a new instance of [Releases](DDNet.Releases.md) from API data.
Not intended to be used, use [Releases.new](DDNet.Releases.md#new) instead.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `rawData` | \{ `difficulty`: `number` ; `height`: `number` ; `mapper`: `string` ; `name`: `string` ; `points`: `number` ; `release`: `string` ; `thumbnail`: `string` ; `tiles`: `string`[] ; `type`: `string` ; `web_preview`: `string` ; `website`: `string` ; `width`: `number`  }[] | The raw data for this map. |

#### Returns

[`Releases`](DDNet.Releases.md)

#### Defined in

[src/classes/other/Releases.ts:56](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Releases.ts#L56)

## Properties

### #rawData

• `Private` **#rawData**: \{ `difficulty`: `number` ; `height`: `number` ; `mapper`: `string` ; `name`: `string` ; `points`: `number` ; `release`: `string` ; `thumbnail`: `string` ; `tiles`: `string`[] ; `type`: `string` ; `web_preview`: `string` ; `website`: `string` ; `width`: `number`  }[]

Raw releases data.

#### Defined in

[src/classes/other/Releases.ts:43](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Releases.ts#L43)

___

### maps

• **maps**: [`Release`](DDNet.Release.md)[]

Array with all the map releases.

#### Defined in

[src/classes/other/Releases.ts:48](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Releases.ts#L48)

___

### cache

▪ `Static` `Private` **cache**: `Keyv`\<`object`, `Record`\<`string`, `unknown`\>\>

Releases responses cache.

#### Defined in

[src/classes/other/Releases.ts:16](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Releases.ts#L16)

___

### ttl

▪ `Static` **ttl**: `number`

"Time-To-Live" - How much time (in milliseconds) before a cached object becomes stale, and thus removed automatically.

Changing this value does not affect old objects.

**`Default`**

```ts
28800000 // 8 hours
```

#### Defined in

[src/classes/other/Releases.ts:27](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Releases.ts#L27)

## Methods

### getServer

▸ **getServer**(`type`): [`Release`](DDNet.Release.md)[]

Get all the releases of a specific [Type](../enums/DDNet.Type.md).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`Type`](../enums/DDNet.Type.md) | The type of the releases. |

#### Returns

[`Release`](DDNet.Release.md)[]

#### Defined in

[src/classes/other/Releases.ts:189](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Releases.ts#L189)

___

### populate

▸ **populate**(`rawData`): `this`

Populate the object with the raw releases data.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `rawData` | \{ `difficulty`: `number` ; `height`: `number` ; `mapper`: `string` ; `name`: `string` ; `points`: `number` ; `release`: `string` ; `thumbnail`: `string` ; `tiles`: `string`[] ; `type`: `string` ; `web_preview`: `string` ; `website`: `string` ; `width`: `number`  }[] | The raw releases data. |

#### Returns

`this`

#### Defined in

[src/classes/other/Releases.ts:142](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Releases.ts#L142)

___

### refresh

▸ **refresh**(): `Promise`\<[`Releases`](DDNet.Releases.md)\>

Refresh the releases data.

#### Returns

`Promise`\<[`Releases`](DDNet.Releases.md)\>

#### Defined in

[src/classes/other/Releases.ts:174](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Releases.ts#L174)

___

### clearCache

▸ **clearCache**(): `Promise`\<`void`\>

Clears the [Releases.cache](DDNet.Releases.md#cache).

#### Returns

`Promise`\<`void`\>

#### Defined in

[src/classes/other/Releases.ts:32](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Releases.ts#L32)

___

### makeRequest

▸ **makeRequest**(`force?`): `Promise`\<[`DDNetError`](DDNet.DDNetError.md) \| \{ `data`: `object` ; `fromCache`: `boolean`  }\>

Fetch the releases data from the API.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `force` | `boolean` | `false` | Wether to bypass the cache. |

#### Returns

`Promise`\<[`DDNetError`](DDNet.DDNetError.md) \| \{ `data`: `object` ; `fromCache`: `boolean`  }\>

#### Defined in

[src/classes/other/Releases.ts:104](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Releases.ts#L104)

___

### new

▸ **new**(`bypassCache?`): `Promise`\<[`Releases`](DDNet.Releases.md)\>

Fetch, parse and construct a new [Releases](DDNet.Releases.md) instance.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `bypassCache` | `boolean` | `false` | Wether to bypass the releases data cache. |

#### Returns

`Promise`\<[`Releases`](DDNet.Releases.md)\>

#### Defined in

[src/classes/other/Releases.ts:68](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Releases.ts#L68)

___

### parseObject

▸ **parseObject**(`data`): \{ `data`: \{ `difficulty`: `number` ; `height`: `number` ; `mapper`: `string` ; `name`: `string` ; `points`: `number` ; `release`: `string` ; `thumbnail`: `string` ; `tiles`: `string`[] ; `type`: `string` ; `web_preview`: `string` ; `website`: `string` ; `width`: `number`  }[] ; `success`: ``true``  } \| \{ `error`: [`DDNetError`](DDNet.DDNetError.md) ; `success`: ``false``  }

Parse an object using the [releases raw data zod schema](../modules/DDNet.md#_schema_releases).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `object` | The object to be parsed. |

#### Returns

\{ `data`: \{ `difficulty`: `number` ; `height`: `number` ; `mapper`: `string` ; `name`: `string` ; `points`: `number` ; `release`: `string` ; `thumbnail`: `string` ; `tiles`: `string`[] ; `type`: `string` ; `web_preview`: `string` ; `website`: `string` ; `width`: `number`  }[] ; `success`: ``true``  } \| \{ `error`: [`DDNetError`](DDNet.DDNetError.md) ; `success`: ``false``  }

#### Defined in

[src/classes/other/Releases.ts:88](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/Releases.ts#L88)
