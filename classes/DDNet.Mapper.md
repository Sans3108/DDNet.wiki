[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / Mapper

# Class: Mapper

[DDNet](../modules/DDNet.md).Mapper

Represents a map author/mapper.

## Table of contents

### Constructors

- [constructor](DDNet.Mapper.md#constructor)

### Properties

- [mapShowcaseUrl](DDNet.Mapper.md#mapshowcaseurl)
- [name](DDNet.Mapper.md#name)
- [playerUrl](DDNet.Mapper.md#playerurl)
- [cache](DDNet.Mapper.md#cache)
- [clearCache](DDNet.Mapper.md#clearcache)
- [setTTL](DDNet.Mapper.md#setttl)

### Methods

- [getMaps](DDNet.Mapper.md#getmaps)
- [toPlayer](DDNet.Mapper.md#toplayer)
- [toString](DDNet.Mapper.md#tostring)
- [search](DDNet.Mapper.md#search)

## Constructors

### constructor

• **new Mapper**(`data`): [`Mapper`](DDNet.Mapper.md)

Construct a new [Mapper](DDNet.Mapper.md) instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.name` | `string` |

#### Returns

[`Mapper`](DDNet.Mapper.md)

#### Defined in

[src/classes/maps/Mapper.ts:46](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Mapper.ts#L46)

## Properties

### mapShowcaseUrl

• **mapShowcaseUrl**: `string`

The ddnet.org url to this author's map showcase page.

#### Defined in

[src/classes/maps/Mapper.ts:36](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Mapper.ts#L36)

___

### name

• **name**: `string`

The name of this author.

#### Defined in

[src/classes/maps/Mapper.ts:31](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Mapper.ts#L31)

___

### playerUrl

• **playerUrl**: `string`

The ddnet.org url to this author's player page.

#### Defined in

[src/classes/maps/Mapper.ts:41](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Mapper.ts#L41)

___

### cache

▪ `Static` `Private` **cache**: [`CacheManager`](DDNet.CacheManager.md)\<`object`\>

Mapper query responses cache. (2h default TTL)

#### Defined in

[src/classes/maps/Mapper.ts:16](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Mapper.ts#L16)

___

### clearCache

▪ `Static` **clearCache**: () => `Promise`\<`void`\>

Clears the [Player.cache](DDNet.Player.md#cache).

#### Type declaration

▸ (): `Promise`\<`void`\>

##### Returns

`Promise`\<`void`\>

#### Defined in

[src/classes/maps/Mapper.ts:26](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Mapper.ts#L26)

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

[src/classes/maps/Mapper.ts:21](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Mapper.ts#L21)

## Methods

### getMaps

▸ **getMaps**(`type?`): `Promise`\<[`Release`](DDNet.Release.md)[]\>

Returns an array of releases by this author.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type?` | [`Type`](../enums/DDNet.Type.md) | If provided, the method will return only releases of this type. |

#### Returns

`Promise`\<[`Release`](DDNet.Release.md)[]\>

#### Defined in

[src/classes/maps/Mapper.ts:55](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Mapper.ts#L55)

___

### toPlayer

▸ **toPlayer**(): `Promise`\<[`Player`](DDNet.Player.md)\>

Returns a new [Player](DDNet.Player.md) object from this author.

#### Returns

`Promise`\<[`Player`](DDNet.Player.md)\>

#### Defined in

[src/classes/maps/Mapper.ts:75](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Mapper.ts#L75)

___

### toString

▸ **toString**(): `string`

Returns the name and mapShowcaseUrl of this Author in markdown format.

#### Returns

`string`

#### Defined in

[src/classes/maps/Mapper.ts:82](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Mapper.ts#L82)

___

### search

▸ **search**(`value`, `force?`): `Promise`\<``null`` \| \{ `mapCount`: `number` ; `name`: `string` ; `toMapper`: () => [`Mapper`](DDNet.Mapper.md) ; `toPlayer`: () => `Promise`\<[`Player`](DDNet.Player.md)\>  }[]\>

Search for a mapper.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `value` | `string` | `undefined` | The value to search for. |
| `force` | `boolean` | `false` | Wether to bypass the cache. |

#### Returns

`Promise`\<``null`` \| \{ `mapCount`: `number` ; `name`: `string` ; `toMapper`: () => [`Mapper`](DDNet.Mapper.md) ; `toPlayer`: () => `Promise`\<[`Player`](DDNet.Player.md)\>  }[]\>

#### Defined in

[src/classes/maps/Mapper.ts:89](https://github.com/Sans3108/DDNet/blob/master/src/classes/maps/Mapper.ts#L89)
