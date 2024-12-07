[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / server

# Class: server

## Constructors

### new server()

```ts
new server(opt?): server
```

#### Parameters

##### opt?

[`serverOptions`](../wiki/toastiebun.TypeAlias.serverOptions)

#### Returns

[`server`](../wiki/Class.server)

#### Example

```ts
const app = new toastiebun.server()

app.get("/", (req, res) => {
	res.send("Hello World!");
})

app.listen("::1", 3000, () => {
	console.log("http://[::1]:3000");
})
```

#### Defined in

[server.ts:34](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/server.ts#L34)

## Properties

### host

```ts
host: string = "";
```

Hostname of the server, once bound

#### Defined in

[server.ts:18](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/server.ts#L18)

***

### port

```ts
port: number = 0;
```

Port of the server, once bound

#### Defined in

[server.ts:20](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/server.ts#L20)

## Methods

### use()

Implements a middleware server for requests.

#### Call Signature

```ts
use(middleware): this
```

Hooks middleware on server.

##### Parameters

###### middleware

[`server`](../wiki/Class.server)

##### Returns

`this`

##### Defined in

[server.ts:39](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/server.ts#L39)

#### Call Signature

```ts
use(path, middleware): this
```

Hooks middleware on path.

##### Parameters

###### path

`string` | `string`[]

###### middleware

[`server`](../wiki/Class.server)

##### Returns

`this`

##### Defined in

[server.ts:41](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/server.ts#L41)

***

### all()

```ts
all(path, fn): server
```

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:68](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/server.ts#L68)

***

### get()

```ts
get(path, fn): server
```

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:69](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/server.ts#L69)

***

### put()

```ts
put(path, fn): server
```

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:70](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/server.ts#L70)

***

### post()

```ts
post(path, fn): server
```

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:71](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/server.ts#L71)

***

### patch()

```ts
patch(path, fn): server
```

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:72](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/server.ts#L72)

***

### delete()

```ts
delete(path, fn): server
```

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:73](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/server.ts#L73)

***

### websocket()

```ts
websocket(path, fn): server
```

#### Parameters

##### path

`string`

##### fn

[`websocketHandler`](../wiki/toastiebun.TypeAlias.websocketHandler)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[server.ts:74](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/server.ts#L74)

***

### listen()

```ts
listen(
   host, 
   port, 
   callback?): boolean
```

Hooks server to an Address and Port

#### Parameters

##### host

`string`

##### port

`number`

##### callback?

(`server`) => `any`

#### Returns

`boolean`

#### See

[server.constructor](../wiki/Class.server#constructors)

#### Defined in

[server.ts:168](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/server.ts#L168)
