[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / CacheManager

# Class: CacheManager\<T\>

[DDNet](../modules/DDNet.md).CacheManager

A simple cache manager.

## Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the cached objects. |

## Table of contents

### Constructors

- [constructor](DDNet.CacheManager.md#constructor)

### Properties

- [store](DDNet.CacheManager.md#store)
- [ttl](DDNet.CacheManager.md#ttl)
- [defaultTTL](DDNet.CacheManager.md#defaultttl)

### Methods

- [clearCache](DDNet.CacheManager.md#clearcache)
- [get](DDNet.CacheManager.md#get)
- [has](DDNet.CacheManager.md#has)
- [set](DDNet.CacheManager.md#set)
- [setTTL](DDNet.CacheManager.md#setttl)

## Constructors

### constructor

• **new CacheManager**\<`T`\>(`namespace`, `ttl?`): [`CacheManager`](DDNet.CacheManager.md)\<`T`\>

Construct a new [CacheManager](DDNet.CacheManager.md) instance.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `namespace` | `string` | The namespace to use for this cache. |
| `ttl?` | `number` | The TTL (Time-To-Live) for objects in cache. **`Default`** ```ts 7200000 // 2 hours ``` |

#### Returns

[`CacheManager`](DDNet.CacheManager.md)\<`T`\>

#### Defined in

[src/classes/other/CacheManager.ts:31](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/CacheManager.ts#L31)

## Properties

### store

• `Private` **store**: `Keyv`\<`T`, `Record`\<`string`, `unknown`\>\>

Data store.

#### Defined in

[src/classes/other/CacheManager.ts:12](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/CacheManager.ts#L12)

___

### ttl

• `Private` **ttl**: `number`

"Time-To-Live" - How much time (in milliseconds) before a cached object becomes stale, and thus removed automatically.

Changing this value does not affect old objects.

**`Default`**

```ts
7200000 // 2 hours
```

#### Defined in

[src/classes/other/CacheManager.ts:21](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/CacheManager.ts#L21)

___

### defaultTTL

▪ `Static` `Private` **defaultTTL**: `number`

Default TTL.

#### Defined in

[src/classes/other/CacheManager.ts:26](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/CacheManager.ts#L26)

## Methods

### clearCache

▸ **clearCache**(): `Promise`\<`void`\>

Clears the [CacheManager.store](DDNet.CacheManager.md#store).

#### Returns

`Promise`\<`void`\>

#### Defined in

[src/classes/other/CacheManager.ts:102](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/CacheManager.ts#L102)

___

### get

▸ **get**(`key`): `Promise`\<`undefined` \| `T`\>

Gets the value of the given key from the cache.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | The key to get. |

#### Returns

`Promise`\<`undefined` \| `T`\>

#### Defined in

[src/classes/other/CacheManager.ts:66](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/CacheManager.ts#L66)

___

### has

▸ **has**(`key`): `Promise`\<`boolean`\>

Checks if the cache has a value for the given key.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | The key to check. |

#### Returns

`Promise`\<`boolean`\>

#### Defined in

[src/classes/other/CacheManager.ts:78](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/CacheManager.ts#L78)

___

### set

▸ **set**(`key`, `value`): `Promise`\<`void`\>

Sets a key to a value in the cache.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | The key to set. |
| `value` | `T` | The value to set. |

#### Returns

`Promise`\<`void`\>

#### Defined in

[src/classes/other/CacheManager.ts:50](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/CacheManager.ts#L50)

___

### setTTL

▸ **setTTL**(`ttlMS?`): `void`

Sets the [CacheManager.ttl](DDNet.CacheManager.md#ttl).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ttlMS?` | `number` | If provided, sets the [CacheManager.ttl](DDNet.CacheManager.md#ttl) to this value, otherwise uses the default value. |

#### Returns

`void`

#### Defined in

[src/classes/other/CacheManager.ts:90](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/CacheManager.ts#L90)
