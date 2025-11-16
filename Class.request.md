[**Documentation**](../wiki/Home)

***

[Documentation](../wiki/Home) / request

# Class: request

Defined in: [request.ts:17](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L17)

## Properties

### baseUrl

```ts
baseUrl: string;
```

Defined in: [request.ts:29](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L29)

If the server has decided to delegate handling of a path to a middleware,
the parent path that caused the handle to capture will be available here.

#### See

[server.use](../wiki/Class.server#use)

***

### path

```ts
path: string;
```

Defined in: [request.ts:36](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L36)

Provides the current path of the request.

#### See

[server.use](../wiki/Class.server#use)

***

### cookies

```ts
cookies: Map<string, string | boolean>;
```

Defined in: [request.ts:41](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L41)

***

### routeStack

```ts
routeStack: route[];
```

Defined in: [request.ts:46](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L46)

Represents a list of all the routes that "caught" the request before this handler.

***

### params

```ts
readonly params: object;
```

Defined in: [request.ts:64](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L64)

Path parameters of the request (if any)

#### Index Signature

```ts
[key: string]: string
```

#### Example

```ts
'/users/:id' -> '/users/a0b1c2d3e4f5g6h7i8j9'
// would result in a 'params' with:
{
	"id" : "a0b1c2d3e4f5g6h7i8j9"
}
```

***

### query

```ts
readonly query: URLSearchParams;
```

Defined in: [request.ts:78](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L78)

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

### ip

```ts
readonly ip: string;
```

Defined in: [request.ts:84](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L84)

Internet Protocal Address of the request.

***

### originalUrl

```ts
originalUrl: string;
```

Defined in: [request.ts:89](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L89)

#### TODO

write info

***

### hostname

```ts
hostname: string;
```

Defined in: [request.ts:95](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L95)

Provided hostname of the request. Not garunteed to be accurate, but is provided using the
`Host` header in the HTTP request

***

### data

```ts
data: any;
```

Defined in: [request.ts:100](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L100)

Request persistent data for developers to manipulate and keep track of.

## Accessors

### headers

#### Get Signature

```ts
get headers(): BunHeadersOverride;
```

Defined in: [request.ts:138](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L138)

HTTP Headers of the request.
[https://datatracker.ietf.org/doc/html/rfc2616#autoid-33](https://datatracker.ietf.org/doc/html/rfc2616#autoid-33)

##### Returns

`BunHeadersOverride`

***

### method

#### Get Signature

```ts
get method(): method;
```

Defined in: [request.ts:143](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L143)

HTTP Method of the request.

##### Returns

[`method`](../wiki/toastiebun.TypeAlias.method)

***

### app

#### Get Signature

```ts
get app(): server;
```

Defined in: [request.ts:149](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L149)

Represents the toastiebun [server](../wiki/Class.server) that is serving the request.

##### See

[server](../wiki/Class.server)

##### Returns

[`server`](../wiki/Class.server)

***

### fresh

#### Get Signature

```ts
get fresh(): boolean;
```

Defined in: [request.ts:161](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L161)

Represents whether the clients cache should or shouldn't be updated

If `true`, the client is indicating that it may have the content requested in its cache

When a client sends the Cache-Control: no-cache request header to indicate an end-
to-end reload request. Further details for how cache validation works can be found in
the HTTP/1.1 Caching Specification [https://tools.ietf.org/html/rfc7234](https://tools.ietf.org/html/rfc7234).

##### See

[stale](../wiki/#stale)

##### Returns

`boolean`

***

### stale

#### Get Signature

```ts
get stale(): boolean;
```

Defined in: [request.ts:173](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L173)

Represents whether the clients cache should or shouldn't be updated

If `true`, the client is indicating that it may have content in its cache that is out of date

When a client sends the Cache-Control: no-cache request header to indicate an end-
to-end reload request. Further details for how cache validation works can be found in
the HTTP/1.1 Caching Specification [https://tools.ietf.org/html/rfc7234](https://tools.ietf.org/html/rfc7234).

##### See

[fresh](../wiki/#fresh)

##### Returns

`boolean`

## Methods

### text()

```ts
text(): Promise<string>;
```

Defined in: [request.ts:182](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L182)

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
json(): Promise<unknown>;
```

Defined in: [request.ts:193](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/request.ts#L193)

Returns json as a promise

#### Returns

`Promise`\<`unknown`\>

#### Example

```ts
const body = await req.json()
console.log(json);
```
