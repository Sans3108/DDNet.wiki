[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / ServerListStatuses

# Class: ServerListStatuses

[DDNet](../modules/DDNet.md).ServerListStatuses

Represents DDNet server statuses.

## Table of contents

### Constructors

- [constructor](DDNet.ServerListStatuses.md#constructor)

### Properties

- [#rawData](DDNet.ServerListStatuses.md##rawdata)
- [lastUpdatedTimestamp](DDNet.ServerListStatuses.md#lastupdatedtimestamp)
- [servers](DDNet.ServerListStatuses.md#servers)

### Methods

- [populate](DDNet.ServerListStatuses.md#populate)
- [refresh](DDNet.ServerListStatuses.md#refresh)
- [makeRequest](DDNet.ServerListStatuses.md#makerequest)
- [new](DDNet.ServerListStatuses.md#new)
- [parseObject](DDNet.ServerListStatuses.md#parseobject)

## Constructors

### constructor

• **new ServerListStatuses**(`rawData`): [`ServerListStatuses`](DDNet.ServerListStatuses.md)

Create a new instance of [ServerListStatuses](DDNet.ServerListStatuses.md) from API data.
Not intended to be used, use [ServerListStatuses.new](DDNet.ServerListStatuses.md#new) instead.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `rawData` | `Object` | The raw data for this. |
| `rawData.servers` | \{ `cpu?`: `number` ; `hdd_total?`: `number` ; `hdd_used?`: `number` ; `host`: `string` ; `load?`: `number` ; `location`: `string` ; `memory_total?`: `number` ; `memory_used?`: `number` ; `name`: `string` ; `network_rx?`: `number` ; `network_tx?`: `number` ; `online4`: `boolean` ; `online6`: `boolean` ; `packets_rx?`: `number` ; `packets_tx?`: `number` ; `swap_total?`: `number` ; `swap_used?`: `number` ; `type`: `string` ; `uptime?`: `string`  }[] | - |
| `rawData.updated` | `string` | - |

#### Returns

[`ServerListStatuses`](DDNet.ServerListStatuses.md)

#### Defined in

[src/classes/other/ServerListStatuses.ts:27](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerListStatuses.ts#L27)

## Properties

### #rawData

• `Private` **#rawData**: `Object`

Raw releases data.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `servers` | \{ `cpu?`: `number` ; `hdd_total?`: `number` ; `hdd_used?`: `number` ; `host`: `string` ; `load?`: `number` ; `location`: `string` ; `memory_total?`: `number` ; `memory_used?`: `number` ; `name`: `string` ; `network_rx?`: `number` ; `network_tx?`: `number` ; `online4`: `boolean` ; `online6`: `boolean` ; `packets_rx?`: `number` ; `packets_tx?`: `number` ; `swap_total?`: `number` ; `swap_used?`: `number` ; `type`: `string` ; `uptime?`: `string`  }[] |
| `updated` | `string` |

#### Defined in

[src/classes/other/ServerListStatuses.ts:15](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerListStatuses.ts#L15)

___

### lastUpdatedTimestamp

• **lastUpdatedTimestamp**: `number`

#### Defined in

[src/classes/other/ServerListStatuses.ts:19](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerListStatuses.ts#L19)

___

### servers

• **servers**: [`ServerStatus`](DDNet.ServerStatus.md)[]

#### Defined in

[src/classes/other/ServerListStatuses.ts:17](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerListStatuses.ts#L17)

## Methods

### populate

▸ **populate**(`rawData`): `this`

Populate the object with the raw server status data.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `rawData` | `Object` | The raw server status data. |
| `rawData.servers` | \{ `cpu?`: `number` ; `hdd_total?`: `number` ; `hdd_used?`: `number` ; `host`: `string` ; `load?`: `number` ; `location`: `string` ; `memory_total?`: `number` ; `memory_used?`: `number` ; `name`: `string` ; `network_rx?`: `number` ; `network_tx?`: `number` ; `online4`: `boolean` ; `online6`: `boolean` ; `packets_rx?`: `number` ; `packets_tx?`: `number` ; `swap_total?`: `number` ; `swap_used?`: `number` ; `type`: `string` ; `uptime?`: `string`  }[] | - |
| `rawData.updated` | `string` | - |

#### Returns

`this`

#### Defined in

[src/classes/other/ServerListStatuses.ts:93](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerListStatuses.ts#L93)

___

### refresh

▸ **refresh**(): `Promise`\<[`ServerListStatuses`](DDNet.ServerListStatuses.md)\>

Refresh the server status data.

#### Returns

`Promise`\<[`ServerListStatuses`](DDNet.ServerListStatuses.md)\>

#### Defined in

[src/classes/other/ServerListStatuses.ts:111](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerListStatuses.ts#L111)

___

### makeRequest

▸ **makeRequest**(): `Promise`\<`object` \| [`DDNetError`](DDNet.DDNetError.md)\>

Fetch the server status data from the API.

#### Returns

`Promise`\<`object` \| [`DDNetError`](DDNet.DDNetError.md)\>

#### Defined in

[src/classes/other/ServerListStatuses.ts:70](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerListStatuses.ts#L70)

___

### new

▸ **new**(): `Promise`\<[`ServerListStatuses`](DDNet.ServerListStatuses.md)\>

Fetch, parse and construct a new [ServerListStatuses](DDNet.ServerListStatuses.md) instance.

#### Returns

`Promise`\<[`ServerListStatuses`](DDNet.ServerListStatuses.md)\>

#### Defined in

[src/classes/other/ServerListStatuses.ts:39](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerListStatuses.ts#L39)

___

### parseObject

▸ **parseObject**(`data`): \{ `data`: \{ `servers`: \{ `cpu?`: `number` ; `hdd_total?`: `number` ; `hdd_used?`: `number` ; `host`: `string` ; `load?`: `number` ; `location`: `string` ; `memory_total?`: `number` ; `memory_used?`: `number` ; `name`: `string` ; `network_rx?`: `number` ; `network_tx?`: `number` ; `online4`: `boolean` ; `online6`: `boolean` ; `packets_rx?`: `number` ; `packets_tx?`: `number` ; `swap_total?`: `number` ; `swap_used?`: `number` ; `type`: `string` ; `uptime?`: `string`  }[] ; `updated`: `string`  } ; `success`: ``true``  } \| \{ `error`: [`DDNetError`](DDNet.DDNetError.md) ; `success`: ``false``  }

Parse an object using the [server status raw data zod schema](../modules/DDNet.md#_schema_status).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `object` | The object to be parsed. |

#### Returns

\{ `data`: \{ `servers`: \{ `cpu?`: `number` ; `hdd_total?`: `number` ; `hdd_used?`: `number` ; `host`: `string` ; `load?`: `number` ; `location`: `string` ; `memory_total?`: `number` ; `memory_used?`: `number` ; `name`: `string` ; `network_rx?`: `number` ; `network_tx?`: `number` ; `online4`: `boolean` ; `online6`: `boolean` ; `packets_rx?`: `number` ; `packets_tx?`: `number` ; `swap_total?`: `number` ; `swap_used?`: `number` ; `type`: `string` ; `uptime?`: `string`  }[] ; `updated`: `string`  } ; `success`: ``true``  } \| \{ `error`: [`DDNetError`](DDNet.DDNetError.md) ; `success`: ``false``  }

#### Defined in

[src/classes/other/ServerListStatuses.ts:54](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerListStatuses.ts#L54)
