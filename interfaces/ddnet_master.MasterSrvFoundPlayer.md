[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [ddnet/master](../modules/ddnet_master.md) / MasterSrvFoundPlayer

# Interface: MasterSrvFoundPlayer

[ddnet/master](../modules/ddnet_master.md).MasterSrvFoundPlayer

Represents a player found on the master server.

## Table of contents

### Properties

- [clan](ddnet_master.MasterSrvFoundPlayer.md#clan)
- [name](ddnet_master.MasterSrvFoundPlayer.md#name)
- [server](ddnet_master.MasterSrvFoundPlayer.md#server)
- [toPlayer](ddnet_master.MasterSrvFoundPlayer.md#toplayer)

## Properties

### clan

• **clan**: `string`

#### Defined in

[src/Master.ts:178](https://github.com/Sans3108/DDNet/blob/master/src/Master.ts#L178)

___

### name

• **name**: `string`

#### Defined in

[src/Master.ts:177](https://github.com/Sans3108/DDNet/blob/master/src/Master.ts#L177)

___

### server

• **server**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `addresses` | `string`[] |
| `name` | `string` |
| `self` | \{ `addresses`: `string`[] ; `info`: \{ `altameda_net?`: `boolean` ; `client_score_kind?`: `string` ; `clients`: \{ `afk?`: `boolean` ; `clan`: `string` ; `country`: `number` ; `is_player`: `boolean` ; `name`: `string` ; `score`: `number` ; `skin?`: \{ `body?`: \{ `color?`: `number` ; `name`: `string`  } ; `color_body?`: `number` ; `color_feet?`: `number` ; `decoration?`: \{ `color?`: `number` ; `name`: `string`  } ; `eyes?`: \{ `color?`: `number` ; `name`: `string`  } ; `feet?`: \{ `color?`: `number` ; `name`: `string`  } ; `hands?`: \{ `color?`: `number` ; `name`: `string`  } ; `marking?`: \{ `color?`: `number` ; `name`: `string`  } ; `name?`: `string`  } ; `team?`: `number`  }[] ; `community?`: \{ `admin`: `string`[] ; `icon`: `string` ; `id`: `string` ; `public_key`: `string` ; `signature`: `string`  } ; `game_type`: `string` ; `map`: \{ `name`: `string` ; `sha256?`: `string` ; `size?`: `number`  } ; `max_clients`: `number` ; `max_players`: `number` ; `name`: `string` ; `passworded`: `boolean` ; `requires_login?`: `boolean` ; `version`: `string`  } ; `location?`: `string`  } |
| `self.addresses` | `string`[] |
| `self.info` | \{ `altameda_net?`: `boolean` ; `client_score_kind?`: `string` ; `clients`: \{ `afk?`: `boolean` ; `clan`: `string` ; `country`: `number` ; `is_player`: `boolean` ; `name`: `string` ; `score`: `number` ; `skin?`: \{ `body?`: \{ `color?`: `number` ; `name`: `string`  } ; `color_body?`: `number` ; `color_feet?`: `number` ; `decoration?`: \{ `color?`: `number` ; `name`: `string`  } ; `eyes?`: \{ `color?`: `number` ; `name`: `string`  } ; `feet?`: \{ `color?`: `number` ; `name`: `string`  } ; `hands?`: \{ `color?`: `number` ; `name`: `string`  } ; `marking?`: \{ `color?`: `number` ; `name`: `string`  } ; `name?`: `string`  } ; `team?`: `number`  }[] ; `community?`: \{ `admin`: `string`[] ; `icon`: `string` ; `id`: `string` ; `public_key`: `string` ; `signature`: `string`  } ; `game_type`: `string` ; `map`: \{ `name`: `string` ; `sha256?`: `string` ; `size?`: `number`  } ; `max_clients`: `number` ; `max_players`: `number` ; `name`: `string` ; `passworded`: `boolean` ; `requires_login?`: `boolean` ; `version`: `string`  } |
| `self.info.altameda_net?` | `boolean` |
| `self.info.client_score_kind?` | `string` |
| `self.info.clients` | \{ `afk?`: `boolean` ; `clan`: `string` ; `country`: `number` ; `is_player`: `boolean` ; `name`: `string` ; `score`: `number` ; `skin?`: \{ `body?`: \{ `color?`: `number` ; `name`: `string`  } ; `color_body?`: `number` ; `color_feet?`: `number` ; `decoration?`: \{ `color?`: `number` ; `name`: `string`  } ; `eyes?`: \{ `color?`: `number` ; `name`: `string`  } ; `feet?`: \{ `color?`: `number` ; `name`: `string`  } ; `hands?`: \{ `color?`: `number` ; `name`: `string`  } ; `marking?`: \{ `color?`: `number` ; `name`: `string`  } ; `name?`: `string`  } ; `team?`: `number`  }[] |
| `self.info.community?` | \{ `admin`: `string`[] ; `icon`: `string` ; `id`: `string` ; `public_key`: `string` ; `signature`: `string`  } |
| `self.info.community.admin` | `string`[] |
| `self.info.community.icon` | `string` |
| `self.info.community.id` | `string` |
| `self.info.community.public_key` | `string` |
| `self.info.community.signature` | `string` |
| `self.info.game_type` | `string` |
| `self.info.map` | \{ `name`: `string` ; `sha256?`: `string` ; `size?`: `number`  } |
| `self.info.map.name` | `string` |
| `self.info.map.sha256?` | `string` |
| `self.info.map.size?` | `number` |
| `self.info.max_clients` | `number` |
| `self.info.max_players` | `number` |
| `self.info.name` | `string` |
| `self.info.passworded` | `boolean` |
| `self.info.requires_login?` | `boolean` |
| `self.info.version` | `string` |
| `self.location?` | `string` |

#### Defined in

[src/Master.ts:180](https://github.com/Sans3108/DDNet/blob/master/src/Master.ts#L180)

___

### toPlayer

• **toPlayer**: () => `Promise`\<[`Player`](../classes/DDNet.Player.md)\>

#### Type declaration

▸ (): `Promise`\<[`Player`](../classes/DDNet.Player.md)\>

##### Returns

`Promise`\<[`Player`](../classes/DDNet.Player.md)\>

#### Defined in

[src/Master.ts:179](https://github.com/Sans3108/DDNet/blob/master/src/Master.ts#L179)
