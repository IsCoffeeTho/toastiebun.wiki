[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / request

# Class: request

## Properties

### baseUrl

```ts
baseUrl: string;
```

If the server has decided to delegate handling of a path to a middleware,
the parent path that caused the handle to capture will be available here.

#### See

[server.use](../wiki/Class.server#use)

#### Defined in

[request.ts:23](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L23)

***

### path

```ts
path: string;
```

Provides the current path of the request.

#### See

[server.use](../wiki/Class.server#use)

#### Defined in

[request.ts:30](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L30)

***

### cookies

```ts
cookies: Map<string, string | boolean>;
```

#### TODO

write info

#### Defined in

[request.ts:35](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L35)

***

### routeStack

```ts
routeStack: route[];
```

Represents a list of all the routes that "caught" the request before this handler.

#### Defined in

[request.ts:40](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L40)

***

### params

```ts
readonly params: object;
```

Search parameters of the request (if any)

#### Index Signature

 \[`key`: `string`\]: `string`

#### Example

```ts
'/users/:id' -> '/users/a0b1c2d3e4f5g6h7i8j9'
// would result in a 'params' with:
`{"id":"a0b1c2d3e4f5g6h7i8j9"}`
```

#### Defined in

[request.ts:56](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L56)

***

### query

```ts
readonly query: URLSearchParams;
```

Search query of the request (if any)

#### Example

```ts
// example.ts

// GET /users/search?name=john 
.get("/users/search", (req, res) => {
	console.log(req.query.get("name")); // "john"
})
```

#### Defined in

[request.ts:70](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L70)

***

### originalUrl

```ts
originalUrl: string;
```

#### TODO

write info

#### Defined in

[request.ts:75](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L75)

***

### hostname

```ts
hostname: string;
```

Provided hostname of the request. Not garunteed to be accurate, but is provided using the
`Host` header in the HTTP request

#### Defined in

[request.ts:81](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L81)

***

### data

```ts
data: any;
```

Request persistent data for developers to manipulate and keep track of.

#### Defined in

[request.ts:86](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L86)

## Accessors

### headers

#### Get Signature

```ts
get headers(): Headers
```

HTTP Headers of the request.
[https://datatracker.ietf.org/doc/html/rfc2616#autoid-33](https://datatracker.ietf.org/doc/html/rfc2616#autoid-33)

##### Returns

`Headers`

#### Defined in

[request.ts:124](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L124)

***

### method

#### Get Signature

```ts
get method(): method
```

HTTP Method of the request.

##### Returns

[`method`](../wiki/toastiebun.TypeAlias.method)

#### Defined in

[request.ts:129](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L129)

***

### ip

#### Get Signature

```ts
get ip(): RequestDestination
```

Internet Protocal Address of the request.

##### Returns

`RequestDestination`

#### Defined in

[request.ts:135](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L135)

***

### app

#### Get Signature

```ts
get app(): server
```

Represents the toastiebun [server](../wiki/Class.server) that is serving the request.

##### See

[server](../wiki/Class.server)

##### Returns

[`server`](../wiki/Class.server)

#### Defined in

[request.ts:141](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L141)

***

### fresh

#### Get Signature

```ts
get fresh(): boolean
```

Represents whether the clients cache should or shouldn't be updated

If `true`, the client is indicating that it may have the content requested in its cache

When a client sends the Cache-Control: no-cache request header to indicate an end-
to-end reload request. Further details for how cache validation works can be found in
the HTTP/1.1 Caching Specification [https://tools.ietf.org/html/rfc7234](https://tools.ietf.org/html/rfc7234).

##### See

[stale](../wiki/Class.request#stale)

##### Returns

`boolean`

#### Defined in

[request.ts:153](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L153)

***

### stale

#### Get Signature

```ts
get stale(): boolean
```

Represents whether the clients cache should or shouldn't be updated

If `true`, the client is indicating that it may have content in its cache that is out of date

When a client sends the Cache-Control: no-cache request header to indicate an end-
to-end reload request. Further details for how cache validation works can be found in
the HTTP/1.1 Caching Specification [https://tools.ietf.org/html/rfc7234](https://tools.ietf.org/html/rfc7234).

##### See

[fresh](../wiki/Class.request#fresh)

##### Returns

`boolean`

#### Defined in

[request.ts:165](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L165)

## Methods

### text()

```ts
text(): Promise<string>
```

Returns text as a promise.

#### Returns

`Promise`\<`string`\>

#### Example

```ts
const body = await req.text()
console.log(body);
```

#### Defined in

[request.ts:174](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L174)

***

### json()

```ts
json(): Promise<unknown>
```

Returns json as a promise

#### Returns

`Promise`\<`unknown`\>

#### Example

```ts
const body = await req.json()
console.log(json);
```

#### Defined in

[request.ts:185](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L185)

***

### routeTrace()

```ts
routeTrace(): string[]
```

#### Returns

`string`[]

#### TODO

write info

#### Defined in

[request.ts:192](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/request.ts#L192)
