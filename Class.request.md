[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / request

# Class: request

Defined in: [request.ts:10](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L10)

## Properties

### baseUrl

```ts
baseUrl: string;
```

Defined in: [request.ts:23](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L23)

If the server has decided to delegate handling of a path to a middleware,
the parent path that caused the handle to capture will be available here.

#### See

[server.use](../wiki/Class.server#use)

***

### path

```ts
path: string;
```

Defined in: [request.ts:30](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L30)

Provides the current path of the request.

#### See

[server.use](../wiki/Class.server#use)

***

### cookies

```ts
cookies: Map<string, string | boolean>;
```

Defined in: [request.ts:35](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L35)

#### TODO

write info

***

### routeStack

```ts
routeStack: route[];
```

Defined in: [request.ts:40](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L40)

Represents a list of all the routes that "caught" the request before this handler.

***

### params

```ts
readonly params: object;
```

Defined in: [request.ts:56](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L56)

Search parameters of the request (if any)

#### Index Signature

```ts
[key: string]: string
```

#### Example

```ts
'/users/:id' -> '/users/a0b1c2d3e4f5g6h7i8j9'
// would result in a 'params' with:
`{"id":"a0b1c2d3e4f5g6h7i8j9"}`
```

***

### query

```ts
readonly query: URLSearchParams;
```

Defined in: [request.ts:70](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L70)

Search query of the request (if any)

#### Example

```ts
// example.ts

// GET /users/search?name=john 
.get("/users/search", (req, res) => {
	console.log(req.query.get("name")); // "john"
})
```

***

### originalUrl

```ts
originalUrl: string;
```

Defined in: [request.ts:75](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L75)

#### TODO

write info

***

### hostname

```ts
hostname: string;
```

Defined in: [request.ts:81](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L81)

Provided hostname of the request. Not garunteed to be accurate, but is provided using the
`Host` header in the HTTP request

***

### data

```ts
data: any;
```

Defined in: [request.ts:86](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L86)

Request persistent data for developers to manipulate and keep track of.

## Accessors

### headers

#### Get Signature

```ts
get headers(): Headers
```

Defined in: [request.ts:124](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L124)

HTTP Headers of the request.
[https://datatracker.ietf.org/doc/html/rfc2616#autoid-33](https://datatracker.ietf.org/doc/html/rfc2616#autoid-33)

##### Returns

`Headers`

***

### method

#### Get Signature

```ts
get method(): method
```

Defined in: [request.ts:129](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L129)

HTTP Method of the request.

##### Returns

[`method`](../wiki/toastiebun.TypeAlias.method)

***

### ip

#### Get Signature

```ts
get ip(): RequestDestination
```

Defined in: [request.ts:135](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L135)

Internet Protocal Address of the request.

##### Returns

`RequestDestination`

***

### app

#### Get Signature

```ts
get app(): server
```

Defined in: [request.ts:141](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L141)

Represents the toastiebun [server](../wiki/Class.server) that is serving the request.

##### See

[server](../wiki/Class.server)

##### Returns

[`server`](../wiki/Class.server)

***

### fresh

#### Get Signature

```ts
get fresh(): boolean
```

Defined in: [request.ts:153](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L153)

Represents whether the clients cache should or shouldn't be updated

If `true`, the client is indicating that it may have the content requested in its cache

When a client sends the Cache-Control: no-cache request header to indicate an end-
to-end reload request. Further details for how cache validation works can be found in
the HTTP/1.1 Caching Specification [https://tools.ietf.org/html/rfc7234](https://tools.ietf.org/html/rfc7234).

##### See

[stale](../wiki/Class.request#stale)

##### Returns

`boolean`

***

### stale

#### Get Signature

```ts
get stale(): boolean
```

Defined in: [request.ts:165](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L165)

Represents whether the clients cache should or shouldn't be updated

If `true`, the client is indicating that it may have content in its cache that is out of date

When a client sends the Cache-Control: no-cache request header to indicate an end-
to-end reload request. Further details for how cache validation works can be found in
the HTTP/1.1 Caching Specification [https://tools.ietf.org/html/rfc7234](https://tools.ietf.org/html/rfc7234).

##### See

[fresh](../wiki/Class.request#fresh)

##### Returns

`boolean`

## Methods

### text()

```ts
text(): Promise<string>
```

Defined in: [request.ts:174](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L174)

Returns text as a promise.

#### Returns

`Promise`\<`string`\>

#### Example

```ts
const body = await req.text()
console.log(body);
```

***

### json()

```ts
json(): Promise<unknown>
```

Defined in: [request.ts:185](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L185)

Returns json as a promise

#### Returns

`Promise`\<`unknown`\>

#### Example

```ts
const body = await req.json()
console.log(json);
```

***

### routeTrace()

```ts
routeTrace(): string[]
```

Defined in: [request.ts:192](https://github.com/IsCoffeeTho/toastiebun/blob/b0856e2151dd3507758dfa257e0685481e1c6b9d/src/request.ts#L192)

#### Returns

`string`[]

#### TODO

write info
