[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / server

# Class: server

Defined in: [src/server.ts:28](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L28)

## Constructors

### Constructor

```ts
new server(opt?): server;
```

Defined in: [src/server.ts:50](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L50)

#### Parameters

##### opt?

`serverOptions`

#### Returns

`server`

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

Defined in: [src/server.ts:34](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L34)

Hostname of the server, once bound

***

### port

```ts
port: number = 0;
```

Defined in: [src/server.ts:36](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L36)

Port of the server, once bound

## Methods

### use()

Implements a middleware server for requests.

#### Call Signature

```ts
use(middleware): this;
```

Defined in: [src/server.ts:55](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L55)

Hooks middleware on server.

##### Parameters

###### middleware

`server`

##### Returns

`this`

#### Call Signature

```ts
use(path, middleware): this;
```

Defined in: [src/server.ts:57](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L57)

Hooks middleware on path.

##### Parameters

###### path

`string` \| `string`[]

###### middleware

`server`

##### Returns

`this`

***

### all()

```ts
all(path, fn): server;
```

Defined in: [src/server.ts:84](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L84)

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

`server`

***

### get()

```ts
get(path, fn): server;
```

Defined in: [src/server.ts:88](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L88)

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

`server`

***

### put()

```ts
put(path, fn): server;
```

Defined in: [src/server.ts:92](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L92)

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

`server`

***

### post()

```ts
post(path, fn): server;
```

Defined in: [src/server.ts:96](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L96)

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

`server`

***

### patch()

```ts
patch(path, fn): server;
```

Defined in: [src/server.ts:100](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L100)

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

`server`

***

### delete()

```ts
delete(path, fn): server;
```

Defined in: [src/server.ts:104](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L104)

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

`server`

***

### query()

```ts
query(path, fn): server;
```

Defined in: [src/server.ts:108](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L108)

#### Parameters

##### path

`string`

##### fn

[`handlerFunction`](../wiki/toastiebun.TypeAlias.handlerFunction)

#### Returns

`server`

***

### websocket()

```ts
websocket(path, fn): server;
```

Defined in: [src/server.ts:112](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L112)

#### Parameters

##### path

`string`

##### fn

[`websocketHandler`](../wiki/toastiebun.TypeAlias.websocketHandler)

#### Returns

`server`

***

### options()

```ts
options(path, options): server;
```

Defined in: [src/server.ts:124](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L124)

#### Parameters

##### path

`string`

##### options

[`CORSOptions`](../wiki/TypeAlias.CORSOptions) \| `null`

#### Returns

`server`

***

### error()

```ts
error(fn): server;
```

Defined in: [src/server.ts:134](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L134)

#### Parameters

##### fn

[`errorHandlerFunction`](../wiki/toastiebun.TypeAlias.errorHandlerFunction)

#### Returns

`server`

***

### listen()

```ts
listen(
   host, 
   port, 
   callback?
): boolean;
```

Defined in: [src/server.ts:233](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/server.ts#L233)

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

[server.constructor](../wiki/#constructor)
