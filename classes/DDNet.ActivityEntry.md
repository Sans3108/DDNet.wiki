[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / ActivityEntry

# Class: ActivityEntry

[DDNet](../modules/DDNet.md).ActivityEntry

Represents a player activity entry.

## Table of contents

### Constructors

- [constructor](DDNet.ActivityEntry.md#constructor)

### Properties

- [hours](DDNet.ActivityEntry.md#hours)
- [timestamp](DDNet.ActivityEntry.md#timestamp)

## Constructors

### constructor

• **new ActivityEntry**(`data`): [`ActivityEntry`](DDNet.ActivityEntry.md)

Construct a new [ActivityEntry](DDNet.ActivityEntry.md) instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Object` |
| `data.date` | `string` |
| `data.hoursPlayed` | `number` |

#### Returns

[`ActivityEntry`](DDNet.ActivityEntry.md)

#### Defined in

src/classes/players/ActivityEntry.ts:31

## Properties

### hours

• **hours**: `number`

Number of hours played on this day.

**`Remarks`**

This can be 0 if less than an hour has been played on this day.

#### Defined in

src/classes/players/ActivityEntry.ts:26

___

### timestamp

• **timestamp**: `number`

The timestamp of this activity.

**`Remarks`**

Internally, this timestamp is only accurate to the day (hours, minutes etc. are zeroed out)
because the data this gets generated from is in the ISO 8601 format as per python's `Datetime#isoformat` method
thus only providing the day, month and year of this activity.

**`See`**

[Original](https://github.com/ddnet/ddnet-scripts/blob/8e0909edbeb5d7a6446349dc66a3beb0f5ddccc7/servers/scripts/players.py#L537)

#### Defined in

src/classes/players/ActivityEntry.ts:19
