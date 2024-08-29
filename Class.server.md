[**toastiebun**](../wiki/Home) • **Docs**

***

[toastiebun](../wiki/globals) / server

# Class: server

## See

[toastiebun.serverOptions](../wiki/toastiebun.TypeAlias.serverOptions)

## Example

```ts
const app = new toastiebun.server()

app.get("/", (req, res) => {
	res.send("Hello World!");
})

app.listen("::1", 3000, () => {
	console.log("http://[::1]:3000");
})
```

## Constructors

### new server()

> **new server**(`opt`?): [`server`](../wiki/Class.server)

#### Parameters

• **opt?**: [`serverOptions`](../wiki/toastiebun.TypeAlias.serverOptions)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:34](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/server.ts#L34)

## Properties

### host

> **host**: `string`

#### Defined in

[server.ts:31](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/server.ts#L31)

***

### port

> **port**: `number`

#### Defined in

[server.ts:32](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/server.ts#L32)

## Methods

### all()

> **all**(`path`, `fn`): [`server`](../wiki/Class.server)

#### Parameters

• **path**: `string`

• **fn**: [`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:66](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/server.ts#L66)

***

### delete()

> **delete**(`path`, `fn`): [`server`](../wiki/Class.server)

#### Parameters

• **path**: `string`

• **fn**: [`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:71](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/server.ts#L71)

***

### get()

> **get**(`path`, `fn`): [`server`](../wiki/Class.server)

#### Parameters

• **path**: `string`

• **fn**: [`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:67](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/server.ts#L67)

***

### listen()

> **listen**(`host`, `port`, `fn`?): `boolean`

#### Parameters

• **host**: `string`

• **port**: `number`

• **fn?**

#### Returns

`boolean`

#### Defined in

[server.ts:161](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/server.ts#L161)

***

### patch()

> **patch**(`path`, `fn`): [`server`](../wiki/Class.server)

#### Parameters

• **path**: `string`

• **fn**: [`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:70](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/server.ts#L70)

***

### post()

> **post**(`path`, `fn`): [`server`](../wiki/Class.server)

#### Parameters

• **path**: `string`

• **fn**: [`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:69](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/server.ts#L69)

***

### put()

> **put**(`path`, `fn`): [`server`](../wiki/Class.server)

#### Parameters

• **path**: `string`

• **fn**: [`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:68](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/server.ts#L68)

***

### trickleRequest()

> **trickleRequest**(`req`, `res`, `next`): `Promise`\<`boolean`\>

#### Parameters

• **req**: [`request`](../wiki/Class.request)

• **res**: [`response`](../wiki/Class.response)

• **next**: [`nextFn`](../wiki/toastiebun.TypeAlias.nextFn)

#### Returns

`Promise`\<`boolean`\>

#### Defined in

[server.ts:112](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/server.ts#L112)

***

### use()

> **use**(`path`, `middleware`?): [`server`](../wiki/Class.server)

#### Parameters

• **path**: `string` \| `string`[] \| [`server`](../wiki/Class.server)

• **middleware?**: [`server`](../wiki/Class.server)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:43](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/server.ts#L43)

***

### websocket()

> **websocket**(`path`, `fn`): [`server`](../wiki/Class.server)

#### Parameters

• **path**: `string`

• **fn**: [`websocketHandler`](../wiki/toastiebun.TypeAlias.websocketHandler)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:72](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/server.ts#L72)
