[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / server

# Class: server

Defined in: [server.ts:13](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L13)

## Constructors

### new server()

```ts
new server(opt?): server
```

Defined in: [server.ts:34](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L34)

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

## Properties

### host

```ts
host: string = "";
```

Defined in: [server.ts:18](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L18)

Hostname of the server, once bound

***

### port

```ts
port: number = 0;
```

Defined in: [server.ts:20](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L20)

Port of the server, once bound

## Methods

### use()

Implements a middleware server for requests.

#### Call Signature

```ts
use(middleware): this
```

Defined in: [server.ts:39](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L39)

Hooks middleware on server.

##### Parameters

###### middleware

[`server`](../wiki/Class.server)

##### Returns

`this`

#### Call Signature

```ts
use(path, middleware): this
```

Defined in: [server.ts:41](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L41)

Hooks middleware on path.

##### Parameters

###### path

`string` | `string`[]

###### middleware

[`server`](../wiki/Class.server)

##### Returns

`this`

***

### all()

```ts
all(path, fn): server
```

Defined in: [server.ts:68](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L68)

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

***

### get()

```ts
get(path, fn): server
```

Defined in: [server.ts:69](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L69)

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

***

### put()

```ts
put(path, fn): server
```

Defined in: [server.ts:70](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L70)

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

***

### post()

```ts
post(path, fn): server
```

Defined in: [server.ts:71](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L71)

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

***

### patch()

```ts
patch(path, fn): server
```

Defined in: [server.ts:72](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L72)

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

***

### delete()

```ts
delete(path, fn): server
```

Defined in: [server.ts:73](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L73)

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

[`server`](../wiki/Class.server)

***

### websocket()

```ts
websocket(path, fn): server
```

Defined in: [server.ts:74](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L74)

#### Parameters

##### path

`string`

##### fn

[`websocketHandler`](../wiki/toastiebun.TypeAlias.websocketHandler)

#### Returns

[`server`](../wiki/Class.server)

***

### listen()

```ts
listen(
   host, 
   port, 
   callback?): boolean
```

Defined in: [server.ts:168](https://github.com/IsCoffeeTho/toastiebun/blob/981c459a335fb0c6b870014ba24220db92a8e805/src/server.ts#L168)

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
