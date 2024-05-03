[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / DDNet

# Module: DDNet

The main part of this package, and your starting point for using DDNet data in your own program.

## Table of contents

### References

- [findPlayer](DDNet.md#findplayer)

### Enumerations

- [Country](../enums/DDNet.Country.md)
- [Region](../enums/DDNet.Region.md)
- [Tile](../enums/DDNet.Tile.md)
- [Type](../enums/DDNet.Type.md)

### Classes

- [Activity](../classes/DDNet.Activity.md)
- [ActivityEntry](../classes/DDNet.ActivityEntry.md)
- [CacheManager](../classes/DDNet.CacheManager.md)
- [CompletedMapStats](../classes/DDNet.CompletedMapStats.md)
- [DDNetError](../classes/DDNet.DDNetError.md)
- [Finish](../classes/DDNet.Finish.md)
- [Finishes](../classes/DDNet.Finishes.md)
- [GlobalLeaderboard](../classes/DDNet.GlobalLeaderboard.md)
- [Leaderboard](../classes/DDNet.Leaderboard.md)
- [Map](../classes/DDNet.Map.md)
- [MapStatsBase](../classes/DDNet.MapStatsBase.md)
- [Mapper](../classes/DDNet.Mapper.md)
- [MaxFinish](../classes/DDNet.MaxFinish.md)
- [Partner](../classes/DDNet.Partner.md)
- [Player](../classes/DDNet.Player.md)
- [RecentFinish](../classes/DDNet.RecentFinish.md)
- [Release](../classes/DDNet.Release.md)
- [Releases](../classes/DDNet.Releases.md)
- [ServerListStatuses](../classes/DDNet.ServerListStatuses.md)
- [ServerStats](../classes/DDNet.ServerStats.md)
- [ServerStatus](../classes/DDNet.ServerStatus.md)
- [Servers](../classes/DDNet.Servers.md)
- [UncompletedMapStats](../classes/DDNet.UncompletedMapStats.md)

### Interfaces

- [Rank](../interfaces/DDNet.Rank.md)

### Type Aliases

- [\_MapsJson](DDNet.md#_mapsjson)
- [\_MapsQuery](DDNet.md#_mapsquery)
- [\_MapsQueryMapper](DDNet.md#_mapsquerymapper)
- [\_PlayersJson](DDNet.md#_playersjson)
- [\_PlayersJson2](DDNet.md#_playersjson2)
- [\_PlayersQuery](DDNet.md#_playersquery)
- [\_Releases](DDNet.md#_releases)
- [\_ServerStatus](DDNet.md#_serverstatus)

### Variables

- [\_Schema\_maps\_json](DDNet.md#_schema_maps_json)
- [\_Schema\_maps\_qmapper](DDNet.md#_schema_maps_qmapper)
- [\_Schema\_maps\_query](DDNet.md#_schema_maps_query)
- [\_Schema\_players\_json](DDNet.md#_schema_players_json)
- [\_Schema\_players\_json2](DDNet.md#_schema_players_json2)
- [\_Schema\_players\_query](DDNet.md#_schema_players_query)
- [\_Schema\_releases](DDNet.md#_schema_releases)
- [\_Schema\_status](DDNet.md#_schema_status)

### Functions

- [dePythonifyTime](DDNet.md#depythonifytime)
- [getImageUrl](DDNet.md#getimageurl)
- [slugify](DDNet.md#slugify)
- [splitMappers](DDNet.md#splitmappers)
- [timeString](DDNet.md#timestring)

## References

### findPlayer

Re-exports [findPlayer](ddnet_master.md#findplayer)

## Type Aliases

### \_MapsJson

Ƭ **\_MapsJson**: `z.infer`\<typeof [`_Schema_maps_json`](DDNet.md#_schema_maps_json)\>

Raw player data type, inferred from [_Schema_maps_json](DDNet.md#_schema_maps_json)

#### Defined in

[src/schemas/maps/json.ts:67](https://github.com/Sans3108/DDNet/blob/master/src/schemas/maps/json.ts#L67)

___

### \_MapsQuery

Ƭ **\_MapsQuery**: `z.infer`\<typeof [`_Schema_maps_query`](DDNet.md#_schema_maps_query)\>

Map query array type, inferred from [_Schema_maps_query](DDNet.md#_schema_maps_query)

#### Defined in

[src/schemas/maps/query.ts:26](https://github.com/Sans3108/DDNet/blob/master/src/schemas/maps/query.ts#L26)

___

### \_MapsQueryMapper

Ƭ **\_MapsQueryMapper**: `z.infer`\<typeof [`_Schema_maps_qmapper`](DDNet.md#_schema_maps_qmapper)\>

Mapper query array type, inferred from [_Schema_maps_qmapper](DDNet.md#_schema_maps_qmapper)

#### Defined in

[src/schemas/maps/qmapper.ts:25](https://github.com/Sans3108/DDNet/blob/master/src/schemas/maps/qmapper.ts#L25)

___

### \_PlayersJson

Ƭ **\_PlayersJson**: `z.infer`\<typeof [`_Schema_players_json`](DDNet.md#_schema_players_json)\>

All completed map names of a player array type, inferred from [_Schema_players_json](DDNet.md#_schema_players_json)

#### Defined in

[src/schemas/players/json.ts:20](https://github.com/Sans3108/DDNet/blob/master/src/schemas/players/json.ts#L20)

___

### \_PlayersJson2

Ƭ **\_PlayersJson2**: `z.infer`\<typeof [`_Schema_players_json2`](DDNet.md#_schema_players_json2)\>

Raw player data type, inferred from [_Schema_players_json2](DDNet.md#_schema_players_json2)

#### Defined in

[src/schemas/players/json2.ts:153](https://github.com/Sans3108/DDNet/blob/master/src/schemas/players/json2.ts#L153)

___

### \_PlayersQuery

Ƭ **\_PlayersQuery**: `z.infer`\<typeof [`_Schema_players_query`](DDNet.md#_schema_players_query)\>

Player query array type, inferred from [_Schema_players_query](DDNet.md#_schema_players_query)

#### Defined in

[src/schemas/players/query.ts:25](https://github.com/Sans3108/DDNet/blob/master/src/schemas/players/query.ts#L25)

___

### \_Releases

Ƭ **\_Releases**: `z.infer`\<typeof [`_Schema_releases`](DDNet.md#_schema_releases)\>

Releases data type, inferred from [_Schema_releases](DDNet.md#_schema_releases)

#### Defined in

[src/schemas/other/releases.ts:35](https://github.com/Sans3108/DDNet/blob/master/src/schemas/other/releases.ts#L35)

___

### \_ServerStatus

Ƭ **\_ServerStatus**: `z.infer`\<typeof [`_Schema_status`](DDNet.md#_schema_status)\>

Releases data type, inferred from [_Schema_status](DDNet.md#_schema_status)

#### Defined in

[src/schemas/other/status.ts:24](https://github.com/Sans3108/DDNet/blob/master/src/schemas/other/status.ts#L24)

## Variables

### \_Schema\_maps\_json

• `Const` **\_Schema\_maps\_json**: `ZodObject`\<\{ `biggest_team`: `ZodNumber` ; `difficulty`: `ZodNumber` ; `finishers`: `ZodOptional`\<`ZodNumber`\> ; `finishes`: `ZodOptional`\<`ZodNumber`\> ; `first_finish`: `ZodOptional`\<`ZodNumber`\> ; `height`: `ZodNumber` ; `last_finish`: `ZodOptional`\<`ZodNumber`\> ; `mapper`: `ZodString` ; `max_finishes`: `ZodArray`\<`ZodObject`\<\{ `max_timestamp`: `ZodNumber` ; `min_timestamp`: `ZodNumber` ; `num`: `ZodNumber` ; `player`: `ZodString` ; `rank`: `ZodNumber` ; `time`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `max_timestamp`: `number` ; `min_timestamp`: `number` ; `num`: `number` ; `player`: `string` ; `rank`: `number` ; `time`: `number`  }, \{ `max_timestamp`: `number` ; `min_timestamp`: `number` ; `num`: `number` ; `player`: `string` ; `rank`: `number` ; `time`: `number`  }\>, ``"many"``\> ; `median_time`: `ZodOptional`\<`ZodNumber`\> ; `name`: `ZodString` ; `points`: `ZodNumber` ; `ranks`: `ZodArray`\<`ZodObject`\<\{ `country`: `ZodString` ; `player`: `ZodString` ; `rank`: `ZodNumber` ; `time`: `ZodNumber` ; `timestamp`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `country`: `string` ; `player`: `string` ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }, \{ `country`: `string` ; `player`: `string` ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }\>, ``"many"``\> ; `release`: `ZodOptional`\<`ZodNumber`\> ; `team_ranks`: `ZodArray`\<`ZodObject`\<\{ `country`: `ZodString` ; `players`: `ZodArray`\<`ZodString`, ``"many"``\> ; `rank`: `ZodNumber` ; `time`: `ZodNumber` ; `timestamp`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `country`: `string` ; `players`: `string`[] ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }, \{ `country`: `string` ; `players`: `string`[] ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }\>, ``"many"``\> ; `thumbnail`: `ZodString` ; `tiles`: `ZodArray`\<`ZodString`, ``"many"``\> ; `type`: `ZodString` ; `web_preview`: `ZodString` ; `website`: `ZodString` ; `width`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `biggest_team`: `number` ; `difficulty`: `number` ; `finishers?`: `number` ; `finishes?`: `number` ; `first_finish?`: `number` ; `height`: `number` ; `last_finish?`: `number` ; `mapper`: `string` ; `max_finishes`: \{ `max_timestamp`: `number` ; `min_timestamp`: `number` ; `num`: `number` ; `player`: `string` ; `rank`: `number` ; `time`: `number`  }[] ; `median_time?`: `number` ; `name`: `string` ; `points`: `number` ; `ranks`: \{ `country`: `string` ; `player`: `string` ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] ; `release?`: `number` ; `team_ranks`: \{ `country`: `string` ; `players`: `string`[] ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] ; `thumbnail`: `string` ; `tiles`: `string`[] ; `type`: `string` ; `web_preview`: `string` ; `website`: `string` ; `width`: `number`  }, \{ `biggest_team`: `number` ; `difficulty`: `number` ; `finishers?`: `number` ; `finishes?`: `number` ; `first_finish?`: `number` ; `height`: `number` ; `last_finish?`: `number` ; `mapper`: `string` ; `max_finishes`: \{ `max_timestamp`: `number` ; `min_timestamp`: `number` ; `num`: `number` ; `player`: `string` ; `rank`: `number` ; `time`: `number`  }[] ; `median_time?`: `number` ; `name`: `string` ; `points`: `number` ; `ranks`: \{ `country`: `string` ; `player`: `string` ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] ; `release?`: `number` ; `team_ranks`: \{ `country`: `string` ; `players`: `string`[] ; `rank`: `number` ; `time`: `number` ; `timestamp`: `number`  }[] ; `thumbnail`: `string` ; `tiles`: `string`[] ; `type`: `string` ; `web_preview`: `string` ; `website`: `string` ; `width`: `number`  }\>

The zod schema for map data.

**`See`**

[maps.py](https://github.com/ddnet/ddnet-scripts/blob/master/servers/scripts/maps.py)

#### Defined in

[src/schemas/maps/json.ts:13](https://github.com/Sans3108/DDNet/blob/master/src/schemas/maps/json.ts#L13)

___

### \_Schema\_maps\_qmapper

• `Const` **\_Schema\_maps\_qmapper**: `ZodArray`\<`ZodObject`\<\{ `mapper`: `ZodString` ; `num_maps`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `mapper`: `string` ; `num_maps`: `number`  }, \{ `mapper`: `string` ; `num_maps`: `number`  }\>, ``"many"``\>

The zod schema for mapper queries.

**`See`**

[maps.py](https://github.com/ddnet/ddnet-scripts/blob/master/servers/scripts/maps.py)

#### Defined in

[src/schemas/maps/qmapper.ts:13](https://github.com/Sans3108/DDNet/blob/master/src/schemas/maps/qmapper.ts#L13)

___

### \_Schema\_maps\_query

• `Const` **\_Schema\_maps\_query**: `ZodArray`\<`ZodObject`\<\{ `mapper`: `ZodString` ; `name`: `ZodString` ; `type`: `ZodString`  }, ``"strip"``, `ZodTypeAny`, \{ `mapper`: `string` ; `name`: `string` ; `type`: `string`  }, \{ `mapper`: `string` ; `name`: `string` ; `type`: `string`  }\>, ``"many"``\>

The zod schema for map queries.

**`See`**

[maps.py](https://github.com/ddnet/ddnet-scripts/blob/master/servers/scripts/maps.py)

#### Defined in

[src/schemas/maps/query.ts:13](https://github.com/Sans3108/DDNet/blob/master/src/schemas/maps/query.ts#L13)

___

### \_Schema\_players\_json

• `Const` **\_Schema\_players\_json**: `ZodArray`\<`ZodString`, ``"many"``\>

The zod schema for all completed map names of a player.

**`See`**

[players.py](https://github.com/ddnet/ddnet-scripts/blob/master/servers/scripts/players.py)

#### Defined in

[src/schemas/players/json.ts:13](https://github.com/Sans3108/DDNet/blob/master/src/schemas/players/json.ts#L13)

___

### \_Schema\_players\_json2

• `Const` **\_Schema\_players\_json2**: `ZodObject`\<\{ `activity`: `ZodArray`\<`ZodObject`\<\{ `date`: `ZodString` ; `hours_played`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `date`: `string` ; `hours_played`: `number`  }, \{ `date`: `string` ; `hours_played`: `number`  }\>, ``"many"``\> ; `favorite_partners`: `ZodArray`\<`ZodObject`\<\{ `finishes`: `ZodNumber` ; `name`: `ZodString`  }, ``"strip"``, `ZodTypeAny`, \{ `finishes`: `number` ; `name`: `string`  }, \{ `finishes`: `number` ; `name`: `string`  }\>, ``"many"``\> ; `favorite_server`: `ZodObject`\<\{ `server`: `ZodString`  }, ``"strip"``, `ZodTypeAny`, \{ `server`: `string`  }, \{ `server`: `string`  }\> ; `first_finish`: `ZodObject`\<\{ `map`: `ZodString` ; `time`: `ZodNumber` ; `timestamp`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `map`: `string` ; `time`: `number` ; `timestamp`: `number`  }, \{ `map`: `string` ; `time`: `number` ; `timestamp`: `number`  }\> ; `hours_played_past_365_days`: `ZodNumber` ; `last_finishes`: `ZodArray`\<`ZodObject`\<\{ `country`: `ZodString` ; `map`: `ZodString` ; `time`: `ZodNumber` ; `timestamp`: `ZodNumber` ; `type`: `ZodString`  }, ``"strip"``, `ZodTypeAny`, \{ `country`: `string` ; `map`: `string` ; `time`: `number` ; `timestamp`: `number` ; `type`: `string`  }, \{ `country`: `string` ; `map`: `string` ; `time`: `number` ; `timestamp`: `number` ; `type`: `string`  }\>, ``"many"``\> ; `player`: `ZodString` ; `points`: `ZodIntersection`\<`ZodUnion`\<[`ZodObject`\<\{ `points`: `ZodNumber` ; `rank`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `points`: `number` ; `rank`: `number`  }, \{ `points`: `number` ; `rank`: `number`  }\>, `ZodObject`\<\{ `rank`: `ZodNull`  }, ``"strip"``, `ZodTypeAny`, \{ `rank`: ``null``  }, \{ `rank`: ``null``  }\>]\>, `ZodObject`\<\{ `total`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `total`: `number`  }, \{ `total`: `number`  }\>\> ; `points_last_month`: `ZodUnion`\<[`ZodObject`\<\{ `points`: `ZodNumber` ; `rank`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `points`: `number` ; `rank`: `number`  }, \{ `points`: `number` ; `rank`: `number`  }\>, `ZodObject`\<\{ `rank`: `ZodNull`  }, ``"strip"``, `ZodTypeAny`, \{ `rank`: ``null``  }, \{ `rank`: ``null``  }\>]\> ; `points_last_week`: `ZodUnion`\<[`ZodObject`\<\{ `points`: `ZodNumber` ; `rank`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `points`: `number` ; `rank`: `number`  }, \{ `points`: `number` ; `rank`: `number`  }\>, `ZodObject`\<\{ `rank`: `ZodNull`  }, ``"strip"``, `ZodTypeAny`, \{ `rank`: ``null``  }, \{ `rank`: ``null``  }\>]\> ; `rank`: `ZodUnion`\<[`ZodObject`\<\{ `points`: `ZodNumber` ; `rank`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `points`: `number` ; `rank`: `number`  }, \{ `points`: `number` ; `rank`: `number`  }\>, `ZodObject`\<\{ `rank`: `ZodNull`  }, ``"strip"``, `ZodTypeAny`, \{ `rank`: ``null``  }, \{ `rank`: ``null``  }\>]\> ; `team_rank`: `ZodUnion`\<[`ZodObject`\<\{ `points`: `ZodNumber` ; `rank`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `points`: `number` ; `rank`: `number`  }, \{ `points`: `number` ; `rank`: `number`  }\>, `ZodObject`\<\{ `rank`: `ZodNull`  }, ``"strip"``, `ZodTypeAny`, \{ `rank`: ``null``  }, \{ `rank`: ``null``  }\>]\> ; `types`: `ZodRecord`\<`ZodString`, `ZodObject`\<\{ `maps`: `ZodRecord`\<`ZodString`, `ZodUnion`\<[`ZodObject`\<\{ `finishes`: `ZodLiteral`\<...\> ; `points`: `ZodNumber` ; `total_finishes`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `finishes`: ``0`` ; `points`: `number` ; `total_finishes`: `number`  }, \{ `finishes`: ``0`` ; `points`: `number` ; `total_finishes`: `number`  }\>, `ZodObject`\<\{ `finishes`: `ZodNumber` ; `first_finish`: `ZodNumber` ; `points`: `ZodNumber` ; `rank`: `ZodNumber` ; `team_rank`: `ZodOptional`\<...\> ; `time`: `ZodNumber` ; `total_finishes`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `finishes`: `number` ; `first_finish`: `number` ; `points`: `number` ; `rank`: `number` ; `team_rank?`: ... \| ... ; `time`: `number` ; `total_finishes`: `number`  }, \{ `finishes`: `number` ; `first_finish`: `number` ; `points`: `number` ; `rank`: `number` ; `team_rank?`: ... \| ... ; `time`: `number` ; `total_finishes`: `number`  }\>]\>\> ; `points`: `ZodUnion`\<[`ZodObject`\<\{ `points`: `ZodNumber` ; `rank`: `ZodNumber` ; `total`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `points`: `number` ; `rank`: `number` ; `total`: `number`  }, \{ `points`: `number` ; `rank`: `number` ; `total`: `number`  }\>, `ZodObject`\<\{ `rank`: `ZodNull` ; `total`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `rank`: ``null`` ; `total`: `number`  }, \{ `rank`: ``null`` ; `total`: `number`  }\>]\> ; `rank`: `ZodUnion`\<[`ZodObject`\<\{ `points`: `ZodNumber` ; `rank`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `points`: `number` ; `rank`: `number`  }, \{ `points`: `number` ; `rank`: `number`  }\>, `ZodObject`\<\{ `rank`: `ZodNull`  }, ``"strip"``, `ZodTypeAny`, \{ `rank`: ``null``  }, \{ `rank`: ``null``  }\>]\> ; `team_rank`: `ZodUnion`\<[`ZodObject`\<\{ `points`: `ZodNumber` ; `rank`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `points`: `number` ; `rank`: `number`  }, \{ `points`: `number` ; `rank`: `number`  }\>, `ZodObject`\<\{ `rank`: `ZodNull`  }, ``"strip"``, `ZodTypeAny`, \{ `rank`: ``null``  }, \{ `rank`: ``null``  }\>]\>  }, ``"strip"``, `ZodTypeAny`, \{ `maps`: `Record`\<`string`, \{ `finishes`: ``0`` ; `points`: `number` ; `total_finishes`: `number`  } \| \{ `finishes`: `number` ; `first_finish`: `number` ; `points`: `number` ; `rank`: `number` ; `team_rank?`: `number` ; `time`: `number` ; `total_finishes`: `number`  }\> ; `points`: \{ `points`: `number` ; `rank`: `number` ; `total`: `number`  } \| \{ `rank`: ``null`` ; `total`: `number`  } ; `rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `team_rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  }  }, \{ `maps`: `Record`\<`string`, \{ `finishes`: ``0`` ; `points`: `number` ; `total_finishes`: `number`  } \| \{ `finishes`: `number` ; `first_finish`: `number` ; `points`: `number` ; `rank`: `number` ; `team_rank?`: `number` ; `time`: `number` ; `total_finishes`: `number`  }\> ; `points`: \{ `points`: `number` ; `rank`: `number` ; `total`: `number`  } \| \{ `rank`: ``null`` ; `total`: `number`  } ; `rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `team_rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  }  }\>\>  }, ``"strip"``, `ZodTypeAny`, \{ `activity`: \{ `date`: `string` ; `hours_played`: `number`  }[] ; `favorite_partners`: \{ `finishes`: `number` ; `name`: `string`  }[] ; `favorite_server`: \{ `server`: `string`  } ; `first_finish`: \{ `map`: `string` ; `time`: `number` ; `timestamp`: `number`  } ; `hours_played_past_365_days`: `number` ; `last_finishes`: \{ `country`: `string` ; `map`: `string` ; `time`: `number` ; `timestamp`: `number` ; `type`: `string`  }[] ; `player`: `string` ; `points`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } & \{ `total`: `number`  } ; `points_last_month`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `points_last_week`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `team_rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `types`: `Record`\<`string`, \{ `maps`: `Record`\<`string`, \{ `finishes`: ``0`` ; `points`: `number` ; `total_finishes`: `number`  } \| \{ `finishes`: `number` ; `first_finish`: `number` ; `points`: `number` ; `rank`: `number` ; `team_rank?`: `number` ; `time`: `number` ; `total_finishes`: `number`  }\> ; `points`: \{ `points`: `number` ; `rank`: `number` ; `total`: `number`  } \| \{ `rank`: ``null`` ; `total`: `number`  } ; `rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `team_rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  }  }\>  }, \{ `activity`: \{ `date`: `string` ; `hours_played`: `number`  }[] ; `favorite_partners`: \{ `finishes`: `number` ; `name`: `string`  }[] ; `favorite_server`: \{ `server`: `string`  } ; `first_finish`: \{ `map`: `string` ; `time`: `number` ; `timestamp`: `number`  } ; `hours_played_past_365_days`: `number` ; `last_finishes`: \{ `country`: `string` ; `map`: `string` ; `time`: `number` ; `timestamp`: `number` ; `type`: `string`  }[] ; `player`: `string` ; `points`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } & \{ `total`: `number`  } ; `points_last_month`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `points_last_week`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `team_rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `types`: `Record`\<`string`, \{ `maps`: `Record`\<`string`, \{ `finishes`: ``0`` ; `points`: `number` ; `total_finishes`: `number`  } \| \{ `finishes`: `number` ; `first_finish`: `number` ; `points`: `number` ; `rank`: `number` ; `team_rank?`: `number` ; `time`: `number` ; `total_finishes`: `number`  }\> ; `points`: \{ `points`: `number` ; `rank`: `number` ; `total`: `number`  } \| \{ `rank`: ``null`` ; `total`: `number`  } ; `rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  } ; `team_rank`: \{ `points`: `number` ; `rank`: `number`  } \| \{ `rank`: ``null``  }  }\>  }\>

The zod schema for player data.

**`See`**

[players.py](https://github.com/ddnet/ddnet-scripts/blob/master/servers/scripts/players.py)

#### Defined in

[src/schemas/players/json2.ts:13](https://github.com/Sans3108/DDNet/blob/master/src/schemas/players/json2.ts#L13)

___

### \_Schema\_players\_query

• `Const` **\_Schema\_players\_query**: `ZodArray`\<`ZodObject`\<\{ `name`: `ZodString` ; `points`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `name`: `string` ; `points`: `number`  }, \{ `name`: `string` ; `points`: `number`  }\>, ``"many"``\>

The zod schema for player queries.

**`See`**

[players.py](https://github.com/ddnet/ddnet-scripts/blob/master/servers/scripts/players.py)

#### Defined in

[src/schemas/players/query.ts:13](https://github.com/Sans3108/DDNet/blob/master/src/schemas/players/query.ts#L13)

___

### \_Schema\_releases

• `Const` **\_Schema\_releases**: `ZodArray`\<`ZodObject`\<\{ `difficulty`: `ZodNumber` ; `height`: `ZodNumber` ; `mapper`: `ZodString` ; `name`: `ZodString` ; `points`: `ZodNumber` ; `release`: `ZodString` ; `thumbnail`: `ZodString` ; `tiles`: `ZodArray`\<`ZodString`, ``"many"``\> ; `type`: `ZodString` ; `web_preview`: `ZodString` ; `website`: `ZodString` ; `width`: `ZodNumber`  }, ``"strip"``, `ZodTypeAny`, \{ `difficulty`: `number` ; `height`: `number` ; `mapper`: `string` ; `name`: `string` ; `points`: `number` ; `release`: `string` ; `thumbnail`: `string` ; `tiles`: `string`[] ; `type`: `string` ; `web_preview`: `string` ; `website`: `string` ; `width`: `number`  }, \{ `difficulty`: `number` ; `height`: `number` ; `mapper`: `string` ; `name`: `string` ; `points`: `number` ; `release`: `string` ; `thumbnail`: `string` ; `tiles`: `string`[] ; `type`: `string` ; `web_preview`: `string` ; `website`: `string` ; `width`: `number`  }\>, ``"many"``\>

The zod schema for releases data.

**`See`**

[releases.py](https://github.com/ddnet/ddnet-scripts/blob/master/servers/scripts/releases.py)

#### Defined in

[src/schemas/other/releases.ts:13](https://github.com/Sans3108/DDNet/blob/master/src/schemas/other/releases.ts#L13)

___

### \_Schema\_status

• `Const` **\_Schema\_status**: `ZodObject`\<\{ `servers`: `ZodArray`\<`ZodObject`\<\{ `cpu`: `ZodOptional`\<`ZodNumber`\> ; `hdd_total`: `ZodOptional`\<`ZodNumber`\> ; `hdd_used`: `ZodOptional`\<`ZodNumber`\> ; `host`: `ZodString` ; `load`: `ZodOptional`\<`ZodNumber`\> ; `location`: `ZodString` ; `memory_total`: `ZodOptional`\<`ZodNumber`\> ; `memory_used`: `ZodOptional`\<`ZodNumber`\> ; `name`: `ZodString` ; `network_rx`: `ZodOptional`\<`ZodNumber`\> ; `network_tx`: `ZodOptional`\<`ZodNumber`\> ; `online4`: `ZodBoolean` ; `online6`: `ZodBoolean` ; `packets_rx`: `ZodOptional`\<`ZodNumber`\> ; `packets_tx`: `ZodOptional`\<`ZodNumber`\> ; `swap_total`: `ZodOptional`\<`ZodNumber`\> ; `swap_used`: `ZodOptional`\<`ZodNumber`\> ; `type`: `ZodString` ; `uptime`: `ZodOptional`\<`ZodString`\>  }, ``"strip"``, `ZodTypeAny`, \{ `cpu?`: `number` ; `hdd_total?`: `number` ; `hdd_used?`: `number` ; `host`: `string` ; `load?`: `number` ; `location`: `string` ; `memory_total?`: `number` ; `memory_used?`: `number` ; `name`: `string` ; `network_rx?`: `number` ; `network_tx?`: `number` ; `online4`: `boolean` ; `online6`: `boolean` ; `packets_rx?`: `number` ; `packets_tx?`: `number` ; `swap_total?`: `number` ; `swap_used?`: `number` ; `type`: `string` ; `uptime?`: `string`  }, \{ `cpu?`: `number` ; `hdd_total?`: `number` ; `hdd_used?`: `number` ; `host`: `string` ; `load?`: `number` ; `location`: `string` ; `memory_total?`: `number` ; `memory_used?`: `number` ; `name`: `string` ; `network_rx?`: `number` ; `network_tx?`: `number` ; `online4`: `boolean` ; `online6`: `boolean` ; `packets_rx?`: `number` ; `packets_tx?`: `number` ; `swap_total?`: `number` ; `swap_used?`: `number` ; `type`: `string` ; `uptime?`: `string`  }\>, ``"many"``\> ; `updated`: `ZodString`  }, ``"strip"``, `ZodTypeAny`, \{ `servers`: \{ `cpu?`: `number` ; `hdd_total?`: `number` ; `hdd_used?`: `number` ; `host`: `string` ; `load?`: `number` ; `location`: `string` ; `memory_total?`: `number` ; `memory_used?`: `number` ; `name`: `string` ; `network_rx?`: `number` ; `network_tx?`: `number` ; `online4`: `boolean` ; `online6`: `boolean` ; `packets_rx?`: `number` ; `packets_tx?`: `number` ; `swap_total?`: `number` ; `swap_used?`: `number` ; `type`: `string` ; `uptime?`: `string`  }[] ; `updated`: `string`  }, \{ `servers`: \{ `cpu?`: `number` ; `hdd_total?`: `number` ; `hdd_used?`: `number` ; `host`: `string` ; `load?`: `number` ; `location`: `string` ; `memory_total?`: `number` ; `memory_used?`: `number` ; `name`: `string` ; `network_rx?`: `number` ; `network_tx?`: `number` ; `online4`: `boolean` ; `online6`: `boolean` ; `packets_rx?`: `number` ; `packets_tx?`: `number` ; `swap_total?`: `number` ; `swap_used?`: `number` ; `type`: `string` ; `uptime?`: `string`  }[] ; `updated`: `string`  }\>

The zod schema for server status data.

**`See`**

https://ddnet.org/status/json/stats.json

**`Remarks`**

I'm not sure where the code reponsible for these types lives, so I simply analyzed the output to create the schema.

#### Defined in

[src/schemas/other/status.ts:14](https://github.com/Sans3108/DDNet/blob/master/src/schemas/other/status.ts#L14)

## Functions

### dePythonifyTime

▸ **dePythonifyTime**(`time`): `number`

Converts a python date time string or timestamp into a valid javascript timestamp.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `time` | `string` \| `number` | The time to convert. |

#### Returns

`number`

#### Defined in

[src/util.ts:68](https://github.com/Sans3108/DDNet/blob/master/src/util.ts#L68)

___

### getImageUrl

▸ **getImageUrl**\<`T`\>(`region`, `kind`): \`https://raw.githubusercontent.com/ddnet/ddnet-web/master/www/countryflags/$\{string}.png\`

Gets a direct image url from the provided [Region](../enums/DDNet.Region.md).

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"region"`` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `region` | [`Region`](../enums/DDNet.Region.md) | The region to get the image for. |
| `kind` | `T` | - |

#### Returns

\`https://raw.githubusercontent.com/ddnet/ddnet-web/master/www/countryflags/$\{string}.png\`

#### Defined in

[src/util.ts:454](https://github.com/Sans3108/DDNet/blob/master/src/util.ts#L454)

▸ **getImageUrl**\<`T`\>(`country`, `kind`): \`https://raw.githubusercontent.com/ddnet/ddnet/master/data/countryflags/$\{string}.png\`

Gets a direct image url from the provided [Country](../enums/DDNet.Country.md).

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"country"`` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `country` | [`Country`](../enums/DDNet.Country.md) | The country to get the image for. |
| `kind` | `T` | - |

#### Returns

\`https://raw.githubusercontent.com/ddnet/ddnet/master/data/countryflags/$\{string}.png\`

#### Defined in

[src/util.ts:464](https://github.com/Sans3108/DDNet/blob/master/src/util.ts#L464)

▸ **getImageUrl**\<`T`\>(`tile`, `kind`): \`https://raw.githubusercontent.com/ddnet/ddnet-web/master/www/tiles/$\{string}.png\`

Gets a direct image url from the provided [Tile](../enums/DDNet.Tile.md).

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"tile"`` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tile` | [`Tile`](../enums/DDNet.Tile.md) | The tile to get the image for. |
| `kind` | `T` | - |

#### Returns

\`https://raw.githubusercontent.com/ddnet/ddnet-web/master/www/tiles/$\{string}.png\`

#### Defined in

[src/util.ts:474](https://github.com/Sans3108/DDNet/blob/master/src/util.ts#L474)

___

### slugify

▸ **slugify**(`name`): `string`

Slugifies a name to safely use it in a url.

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`string`

**`See`**

https://github.com/ddnet/ddnet-scripts/blob/master/servers/scripts/ddnet.py#L185

#### Defined in

[src/util.ts:52](https://github.com/Sans3108/DDNet/blob/master/src/util.ts#L52)

___

### splitMappers

▸ **splitMappers**(`mapperNames`): `string`[]

Splits a mapper name string into an array of mapper names.

#### Parameters

| Name | Type |
| :------ | :------ |
| `mapperNames` | `string` |

#### Returns

`string`[]

**`See`**

https://github.com/ddnet/ddnet-scripts/blob/8e0909edbeb5d7a6446349dc66a3beb0f5ddccc7/servers/scripts/ddnet.py#L213

#### Defined in

[src/util.ts:501](https://github.com/Sans3108/DDNet/blob/master/src/util.ts#L501)

___

### timeString

▸ **timeString**(`totalSeconds`): `string`

Converts a number of seconds to a DDNet finish time string.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `totalSeconds` | `number` | The time in seconds to convert. |

#### Returns

`string`

**`Example`**

```ts
"03:23"
```

#### Defined in

[src/util.ts:28](https://github.com/Sans3108/DDNet/blob/master/src/util.ts#L28)
