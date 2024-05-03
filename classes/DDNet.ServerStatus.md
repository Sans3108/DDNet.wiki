[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / ServerStatus

# Class: ServerStatus

[DDNet](../modules/DDNet.md).ServerStatus

Represents a DDNet server's status.

**`Remarks`**

Documentation missing due to my lack of network knowledge.

**`See`**

https://github.com/ddnet/ddnet-scripts/blob/8e0909edbeb5d7a6446349dc66a3beb0f5ddccc7/servers/serverstatus-client.py

## Table of contents

### Constructors

- [constructor](DDNet.ServerStatus.md#constructor)

### Properties

- [cpu](DDNet.ServerStatus.md#cpu)
- [domain](DDNet.ServerStatus.md#domain)
- [hdd\_total](DDNet.ServerStatus.md#hdd_total)
- [hdd\_used](DDNet.ServerStatus.md#hdd_used)
- [host](DDNet.ServerStatus.md#host)
- [load](DDNet.ServerStatus.md#load)
- [location](DDNet.ServerStatus.md#location)
- [memory\_total](DDNet.ServerStatus.md#memory_total)
- [memory\_used](DDNet.ServerStatus.md#memory_used)
- [name](DDNet.ServerStatus.md#name)
- [network\_rx](DDNet.ServerStatus.md#network_rx)
- [network\_tx](DDNet.ServerStatus.md#network_tx)
- [online4](DDNet.ServerStatus.md#online4)
- [online6](DDNet.ServerStatus.md#online6)
- [packets\_rx](DDNet.ServerStatus.md#packets_rx)
- [packets\_tx](DDNet.ServerStatus.md#packets_tx)
- [swap\_total](DDNet.ServerStatus.md#swap_total)
- [swap\_used](DDNet.ServerStatus.md#swap_used)
- [uptime](DDNet.ServerStatus.md#uptime)

## Constructors

### constructor

• **new ServerStatus**(`data`): [`ServerStatus`](DDNet.ServerStatus.md)

Construct a new [ServerStatus](DDNet.ServerStatus.md) instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.cpu?` | `number` |
| `data.hdd_total?` | `number` |
| `data.hdd_used?` | `number` |
| `data.host` | `string` |
| `data.load?` | `number` |
| `data.location` | `string` |
| `data.memory_total?` | `number` |
| `data.memory_used?` | `number` |
| `data.name` | `string` |
| `data.network_rx?` | `number` |
| `data.network_tx?` | `number` |
| `data.online4` | `boolean` |
| `data.online6` | `boolean` |
| `data.packets_rx?` | `number` |
| `data.packets_tx?` | `number` |
| `data.swap_total?` | `number` |
| `data.swap_used?` | `number` |
| `data.type` | `string` |
| `data.uptime?` | `string` |

#### Returns

[`ServerStatus`](DDNet.ServerStatus.md)

#### Defined in

[src/classes/other/ServerStatus.ts:54](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L54)

## Properties

### cpu

• **cpu**: ``null`` \| `number`

#### Defined in

[src/classes/other/ServerStatus.ts:37](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L37)

___

### domain

• **domain**: `string`

#### Defined in

[src/classes/other/ServerStatus.ts:15](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L15)

___

### hdd\_total

• **hdd\_total**: ``null`` \| `number`

#### Defined in

[src/classes/other/ServerStatus.ts:47](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L47)

___

### hdd\_used

• **hdd\_used**: ``null`` \| `number`

#### Defined in

[src/classes/other/ServerStatus.ts:49](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L49)

___

### host

• **host**: `string`

#### Defined in

[src/classes/other/ServerStatus.ts:17](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L17)

___

### load

• **load**: ``null`` \| `number`

#### Defined in

[src/classes/other/ServerStatus.ts:27](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L27)

___

### location

• **location**: `string`

#### Defined in

[src/classes/other/ServerStatus.ts:19](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L19)

___

### memory\_total

• **memory\_total**: ``null`` \| `number`

#### Defined in

[src/classes/other/ServerStatus.ts:39](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L39)

___

### memory\_used

• **memory\_used**: ``null`` \| `number`

#### Defined in

[src/classes/other/ServerStatus.ts:41](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L41)

___

### name

• **name**: `string`

#### Defined in

[src/classes/other/ServerStatus.ts:13](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L13)

___

### network\_rx

• **network\_rx**: ``null`` \| `number`

#### Defined in

[src/classes/other/ServerStatus.ts:29](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L29)

___

### network\_tx

• **network\_tx**: ``null`` \| `number`

#### Defined in

[src/classes/other/ServerStatus.ts:31](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L31)

___

### online4

• **online4**: `boolean`

#### Defined in

[src/classes/other/ServerStatus.ts:21](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L21)

___

### online6

• **online6**: `boolean`

#### Defined in

[src/classes/other/ServerStatus.ts:23](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L23)

___

### packets\_rx

• **packets\_rx**: ``null`` \| `number`

#### Defined in

[src/classes/other/ServerStatus.ts:33](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L33)

___

### packets\_tx

• **packets\_tx**: ``null`` \| `number`

#### Defined in

[src/classes/other/ServerStatus.ts:35](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L35)

___

### swap\_total

• **swap\_total**: ``null`` \| `number`

#### Defined in

[src/classes/other/ServerStatus.ts:43](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L43)

___

### swap\_used

• **swap\_used**: ``null`` \| `number`

#### Defined in

[src/classes/other/ServerStatus.ts:45](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L45)

___

### uptime

• **uptime**: ``null`` \| `string`

#### Defined in

[src/classes/other/ServerStatus.ts:25](https://github.com/Sans3108/DDNet/blob/master/src/classes/other/ServerStatus.ts#L25)
