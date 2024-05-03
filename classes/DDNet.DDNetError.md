[DDNet - v0.4.0](../README.md) / [Modules](../modules.md) / [DDNet](../modules/DDNet.md) / DDNetError

# Class: DDNetError

[DDNet](../modules/DDNet.md).DDNetError

Wrapper class for the Error built-in class, used as a catch all option and to also provide error context.

## Hierarchy

- `Error`

  ↳ **`DDNetError`**

## Table of contents

### Constructors

- [constructor](DDNet.DDNetError.md#constructor)

### Properties

- [cause](DDNet.DDNetError.md#cause)
- [context](DDNet.DDNetError.md#context)
- [message](DDNet.DDNetError.md#message)
- [name](DDNet.DDNetError.md#name)
- [stack](DDNet.DDNetError.md#stack)
- [prepareStackTrace](DDNet.DDNetError.md#preparestacktrace)
- [stackTraceLimit](DDNet.DDNetError.md#stacktracelimit)

### Methods

- [captureStackTrace](DDNet.DDNetError.md#capturestacktrace)

## Constructors

### constructor

• **new DDNetError**(`reason?`, `context?`): [`DDNetError`](DDNet.DDNetError.md)

Create a new instance of [DDNetError](DDNet.DDNetError.md)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `reason?` | `string` | The reason for this error. |
| `context?` | `unknown` | Context for this error, usually an Error object, array or a string, ultimately unknown type. |

#### Returns

[`DDNetError`](DDNet.DDNetError.md)

#### Overrides

Error.constructor

#### Defined in

[src/util.ts:8](https://github.com/Sans3108/DDNet/blob/master/src/util.ts#L8)

## Properties

### cause

• `Optional` **cause**: `unknown`

#### Inherited from

Error.cause

#### Defined in

node_modules/.pnpm/typescript@5.4.5/node_modules/typescript/lib/lib.es2022.error.d.ts:24

___

### context

• `Optional` **context**: `unknown`

Context for this error, usually an Error object, array or a string, ultimately unknown type.

#### Defined in

[src/util.ts:17](https://github.com/Sans3108/DDNet/blob/master/src/util.ts#L17)

___

### message

• **message**: `string`

#### Inherited from

Error.message

#### Defined in

node_modules/.pnpm/typescript@5.4.5/node_modules/typescript/lib/lib.es5.d.ts:1077

___

### name

• **name**: `string`

#### Inherited from

Error.name

#### Defined in

node_modules/.pnpm/typescript@5.4.5/node_modules/typescript/lib/lib.es5.d.ts:1076

___

### stack

• `Optional` **stack**: `string`

#### Inherited from

Error.stack

#### Defined in

node_modules/.pnpm/typescript@5.4.5/node_modules/typescript/lib/lib.es5.d.ts:1078

___

### prepareStackTrace

▪ `Static` `Optional` **prepareStackTrace**: (`err`: `Error`, `stackTraces`: `CallSite`[]) => `any`

Optional override for formatting stack traces

**`See`**

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

#### Type declaration

▸ (`err`, `stackTraces`): `any`

##### Parameters

| Name | Type |
| :------ | :------ |
| `err` | `Error` |
| `stackTraces` | `CallSite`[] |

##### Returns

`any`

#### Inherited from

Error.prepareStackTrace

#### Defined in

node_modules/.pnpm/@types+node@20.10.0/node_modules/@types/node/globals.d.ts:11

___

### stackTraceLimit

▪ `Static` **stackTraceLimit**: `number`

#### Inherited from

Error.stackTraceLimit

#### Defined in

node_modules/.pnpm/@types+node@20.10.0/node_modules/@types/node/globals.d.ts:13

## Methods

### captureStackTrace

▸ **captureStackTrace**(`targetObject`, `constructorOpt?`): `void`

Create .stack property on a target object

#### Parameters

| Name | Type |
| :------ | :------ |
| `targetObject` | `object` |
| `constructorOpt?` | `Function` |

#### Returns

`void`

#### Inherited from

Error.captureStackTrace

#### Defined in

node_modules/.pnpm/@types+node@20.10.0/node_modules/@types/node/globals.d.ts:4
