[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / ddnet/master

# Module: ddnet/master

Generated using the help of https://quicktype.io/

I did not dive into this because the master server is written in rust, and I don't know rust.
Besides types, this is (mostly) undocumented and I'm not sure how correct are the types.

## Table of contents

### Interfaces

- [MasterSrvFoundPlayer](../interfaces/ddnet_master.MasterSrvFoundPlayer.md)

### Type Aliases

- [MasterServerData](ddnet_master.md#masterserverdata)

### Variables

- [\_Schema\_MasterSrv](ddnet_master.md#_schema_mastersrv)

### Functions

- [findPlayer](ddnet_master.md#findplayer)
- [getMasterSrvData](ddnet_master.md#getmastersrvdata)
- [makeMasterRequest](ddnet_master.md#makemasterrequest)

## Type Aliases

### MasterServerData

Ƭ **MasterServerData**: `z.infer`\<typeof [`_Schema_MasterSrv`](ddnet_master.md#_schema_mastersrv)\>

Inferred type of master server data using the zod schema.

#### Defined in

[src/Master.ts:113](https://github.com/Sans3108/DDNet/blob/master/src/Master.ts#L113)

## Variables

### \_Schema\_MasterSrv

• `Const` **\_Schema\_MasterSrv**: `ZodObject`\<\{ `servers`: `ZodArray`\<`ZodObject`\<\{ `addresses`: `ZodArray`\<`ZodString`, ``"many"``\> ; `info`: `ZodObject`\<\{ `altameda_net`: `ZodOptional`\<`ZodBoolean`\> ; `client_score_kind`: `ZodOptional`\<`ZodString`\> ; `clients`: `ZodArray`\<`ZodObject`\<\{ `afk`: `ZodOptional`\<...\> ; `clan`: `ZodString` ; `country`: `ZodNumber` ; `is_player`: `ZodBoolean` ; `name`: `ZodString` ; `score`: `ZodNumber` ; `skin`: `ZodOptional`\<...\> ; `team`: `ZodOptional`\<...\>  }, ``"strip"``, `ZodTypeAny`, \{ `afk?`: ... \| ... \| ... ; `clan`: `string` ; `country`: `number` ; `is_player`: `boolean` ; `name`: `string` ; `score`: `number` ; `skin?`: ... \| ... ; `team?`: ... \| ...  }, \{ `afk?`: ... \| ... \| ... ; `clan`: `string` ; `country`: `number` ; `is_player`: `boolean` ; `name`: `string` ; `score`: `number` ; `skin?`: ... \| ... ; `team?`: ... \| ...  }\>, ``"many"``\> ; `community`: `ZodOptional`\<`ZodObject`\<\{ `admin`: `ZodArray`\<..., ...\> ; `icon`: `ZodString` ; `id`: `ZodString` ; `public_key`: `ZodString` ; `signature`: `ZodString`  }, ``"strip"``, `ZodTypeAny`, \{ `admin`: ...[] ; `icon`: `string` ; `id`: `string` ; `public_key`: `string` ; `signature`: `string`  }, \{ `admin`: ...[] ; `icon`: `string` ; `id`: `string` ; `public_key`: `string` ; `signature`: `string`  }\>\> ; `game_type`: `ZodString` ; `map`: `ZodObject`\<\{ `name`: `ZodString` ; `sha256`: `ZodOptional`\<`ZodString`\> ; `size`: `ZodOptional`\<`ZodNumber`\>  }, ``"strip"``, `ZodTypeAny`, \{ `name`: `string` ; `sha256?`: `string` ; `size?`: `number`  }, \{ `name`: `string` ; `sha256?`: `string` ; `size?`: `number`  }\> ; `max_clients`: `ZodNumber` ; `max_players`: `ZodNumber` ; `name`: `ZodString` ; `passworded`: `ZodBoolean` ; `requires_login`: `ZodOptional`\<`ZodBoolean`\> ; `version`: `ZodString`  }, ``"strip"``, `ZodTypeAny`, \{ `altameda_net?`: `boolean` ; `client_score_kind?`: `string` ; `clients`: \{ `afk?`: `boolean` ; `clan`: `string` ; `country`: `number` ; `is_player`: `boolean` ; `name`: `string` ; `score`: `number` ; `skin?`: \{ `body?`: ... ; `color_body?`: ... ; `color_feet?`: ... ; `decoration?`: ... ; `eyes?`: ... ; `feet?`: ... ; `hands?`: ... ; `marking?`: ... ; `name?`: ...  } ; `team?`: `number`  }[] ; `community?`: \{ `admin`: `string`[] ; `icon`: `string` ; `id`: `string` ; `public_key`: `string` ; `signature`: `string`  } ; `game_type`: `string` ; `map`: \{ `name`: `string` ; `sha256?`: `string` ; `size?`: `number`  } ; `max_clients`: `number` ; `max_players`: `number` ; `name`: `string` ; `passworded`: `boolean` ; `requires_login?`: `boolean` ; `version`: `string`  }, \{ `altameda_net?`: `boolean` ; `client_score_kind?`: `string` ; `clients`: \{ `afk?`: `boolean` ; `clan`: `string` ; `country`: `number` ; `is_player`: `boolean` ; `name`: `string` ; `score`: `number` ; `skin?`: \{ `body?`: ... ; `color_body?`: ... ; `color_feet?`: ... ; `decoration?`: ... ; `eyes?`: ... ; `feet?`: ... ; `hands?`: ... ; `marking?`: ... ; `name?`: ...  } ; `team?`: `number`  }[] ; `community?`: \{ `admin`: `string`[] ; `icon`: `string` ; `id`: `string` ; `public_key`: `string` ; `signature`: `string`  } ; `game_type`: `string` ; `map`: \{ `name`: `string` ; `sha256?`: `string` ; `size?`: `number`  } ; `max_clients`: `number` ; `max_players`: `number` ; `name`: `string` ; `passworded`: `boolean` ; `requires_login?`: `boolean` ; `version`: `string`  }\> ; `location`: `ZodOptional`\<`ZodString`\>  }, ``"strip"``, `ZodTypeAny`, \{ `addresses`: `string`[] ; `info`: \{ `altameda_net?`: `boolean` ; `client_score_kind?`: `string` ; `clients`: \{ `afk?`: `boolean` ; `clan`: `string` ; `country`: `number` ; `is_player`: `boolean` ; `name`: `string` ; `score`: `number` ; `skin?`: \{ `body?`: ... \| ... ; `color_body?`: ... \| ... ; `color_feet?`: ... \| ... ; `decoration?`: ... \| ... ; `eyes?`: ... \| ... ; `feet?`: ... \| ... ; `hands?`: ... \| ... ; `marking?`: ... \| ... ; `name?`: ... \| ...  } ; `team?`: `number`  }[] ; `community?`: \{ `admin`: `string`[] ; `icon`: `string` ; `id`: `string` ; `public_key`: `string` ; `signature`: `string`  } ; `game_type`: `string` ; `map`: \{ `name`: `string` ; `sha256?`: `string` ; `size?`: `number`  } ; `max_clients`: `number` ; `max_players`: `number` ; `name`: `string` ; `passworded`: `boolean` ; `requires_login?`: `boolean` ; `version`: `string`  } ; `location?`: `string`  }, \{ `addresses`: `string`[] ; `info`: \{ `altameda_net?`: `boolean` ; `client_score_kind?`: `string` ; `clients`: \{ `afk?`: `boolean` ; `clan`: `string` ; `country`: `number` ; `is_player`: `boolean` ; `name`: `string` ; `score`: `number` ; `skin?`: \{ `body?`: ... \| ... ; `color_body?`: ... \| ... ; `color_feet?`: ... \| ... ; `decoration?`: ... \| ... ; `eyes?`: ... \| ... ; `feet?`: ... \| ... ; `hands?`: ... \| ... ; `marking?`: ... \| ... ; `name?`: ... \| ...  } ; `team?`: `number`  }[] ; `community?`: \{ `admin`: `string`[] ; `icon`: `string` ; `id`: `string` ; `public_key`: `string` ; `signature`: `string`  } ; `game_type`: `string` ; `map`: \{ `name`: `string` ; `sha256?`: `string` ; `size?`: `number`  } ; `max_clients`: `number` ; `max_players`: `number` ; `name`: `string` ; `passworded`: `boolean` ; `requires_login?`: `boolean` ; `version`: `string`  } ; `location?`: `string`  }\>, ``"many"``\>  }, ``"strip"``, `ZodTypeAny`, \{ `servers`: \{ `addresses`: `string`[] ; `info`: \{ `altameda_net?`: `boolean` ; `client_score_kind?`: `string` ; `clients`: \{ `afk?`: `boolean` ; `clan`: `string` ; `country`: `number` ; `is_player`: `boolean` ; `name`: `string` ; `score`: `number` ; `skin?`: \{ `body?`: \{ `color?`: ... ; `name`: ...  } ; `color_body?`: `number` ; `color_feet?`: `number` ; `decoration?`: \{ `color?`: ... ; `name`: ...  } ; `eyes?`: \{ `color?`: ... ; `name`: ...  } ; `feet?`: \{ `color?`: ... ; `name`: ...  } ; `hands?`: \{ `color?`: ... ; `name`: ...  } ; `marking?`: \{ `color?`: ... ; `name`: ...  } ; `name?`: `string`  } ; `team?`: `number`  }[] ; `community?`: \{ `admin`: `string`[] ; `icon`: `string` ; `id`: `string` ; `public_key`: `string` ; `signature`: `string`  } ; `game_type`: `string` ; `map`: \{ `name`: `string` ; `sha256?`: `string` ; `size?`: `number`  } ; `max_clients`: `number` ; `max_players`: `number` ; `name`: `string` ; `passworded`: `boolean` ; `requires_login?`: `boolean` ; `version`: `string`  } ; `location?`: `string`  }[]  }, \{ `servers`: \{ `addresses`: `string`[] ; `info`: \{ `altameda_net?`: `boolean` ; `client_score_kind?`: `string` ; `clients`: \{ `afk?`: `boolean` ; `clan`: `string` ; `country`: `number` ; `is_player`: `boolean` ; `name`: `string` ; `score`: `number` ; `skin?`: \{ `body?`: \{ `color?`: ... ; `name`: ...  } ; `color_body?`: `number` ; `color_feet?`: `number` ; `decoration?`: \{ `color?`: ... ; `name`: ...  } ; `eyes?`: \{ `color?`: ... ; `name`: ...  } ; `feet?`: \{ `color?`: ... ; `name`: ...  } ; `hands?`: \{ `color?`: ... ; `name`: ...  } ; `marking?`: \{ `color?`: ... ; `name`: ...  } ; `name?`: `string`  } ; `team?`: `number`  }[] ; `community?`: \{ `admin`: `string`[] ; `icon`: `string` ; `id`: `string` ; `public_key`: `string` ; `signature`: `string`  } ; `game_type`: `string` ; `map`: \{ `name`: `string` ; `sha256?`: `string` ; `size?`: `number`  } ; `max_clients`: `number` ; `max_players`: `number` ; `name`: `string` ; `passworded`: `boolean` ; `requires_login?`: `boolean` ; `version`: `string`  } ; `location?`: `string`  }[]  }\>

Zod schema for raw master server data.

**`Remarks`**

Translated from types generated by quicktype.

#### Defined in

[src/Master.ts:22](https://github.com/Sans3108/DDNet/blob/master/src/Master.ts#L22)

## Functions

### findPlayer

▸ **findPlayer**(`value`, `kind?`): `Promise`\<[`MasterSrvFoundPlayer`](../interfaces/ddnet_master.MasterSrvFoundPlayer.md)[] \| ``null``\>

Finds a player on the master server by their name or clan.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `value` | `string` | `undefined` | The value for search for. |
| `kind` | ``"name"`` \| ``"clan"`` | `'name'` | The kind of search to use. **`Default`** ```ts "name" ``` |

#### Returns

`Promise`\<[`MasterSrvFoundPlayer`](../interfaces/ddnet_master.MasterSrvFoundPlayer.md)[] \| ``null``\>

**`Example`**

```ts
const players = await findPlayer('nameless tee');

if (players === null) {
  console.log('Player not found.');
} else {
  console.log(`Found ${players.length} player${players.length > 1 ? 's' : ''}:\n${players.map(p => `${p.server.name} | ${p.server.addresses[0].split('//')[1]} | ${p.name} [${p.clan}]`).join('\n')}`);
}
```

#### Defined in

[src/Master.ts:201](https://github.com/Sans3108/DDNet/blob/master/src/Master.ts#L201)

___

### getMasterSrvData

▸ **getMasterSrvData**(`masterSrv?`): `Promise`\<[`MasterServerData`](ddnet_master.md#masterserverdata)\>

Makes a request to the master server using [makeMasterRequest](ddnet_master.md#makemasterrequest) and parses the data.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `masterSrv?` | `string` | Master server url to use. **`Default`** ```ts "https://master1.ddnet.org/ddnet/15/servers.json" ``` |

#### Returns

`Promise`\<[`MasterServerData`](ddnet_master.md#masterserverdata)\>

#### Defined in

[src/Master.ts:154](https://github.com/Sans3108/DDNet/blob/master/src/Master.ts#L154)

___

### makeMasterRequest

▸ **makeMasterRequest**(`masterSrv?`): `Promise`\<`object` \| [`DDNetError`](../classes/DDNet.DDNetError.md)\>

Makes a request to the master server.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `masterSrv?` | `string` | Master server url to use. **`Default`** ```ts "https://master1.ddnet.org/ddnet/15/servers.json" ``` |

#### Returns

`Promise`\<`object` \| [`DDNetError`](../classes/DDNet.DDNetError.md)\>

**`See`**

https://github.com/ddnet/ddnet/tree/a00d6a311971cafe96f2ec7baf9637a9c5989be4/src/mastersrv

https://master1.ddnet.org/ddnet/15/servers.json

#### Defined in

[src/Master.ts:124](https://github.com/Sans3108/DDNet/blob/master/src/Master.ts#L124)
