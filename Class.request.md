[**toastiebun**](../wiki/Home) • **Docs**

***

[toastiebun](../wiki/globals) / request

# Class: request

## Properties

### baseUrl

> **baseUrl**: `string`

If the server has decided to delegate handling of a path to a middleware,
the parent path that caused the handle to capture will be available here.

#### See

[server.use](../wiki/Class.server#use)

#### Defined in

[request.ts:23](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L23)

***

### cookies

> **cookies**: `Map`\<`string`, `string` \| `boolean`\>

#### TODO

write info

#### Defined in

[request.ts:35](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L35)

***

### data

> **data**: `any`

#### TODO

write info

#### Defined in

[request.ts:85](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L85)

***

### hostname

> **hostname**: `string`

Provided hostname of the request. Not garunteed to be accurate, but is provided using the
`Host` header in the HTTP request

#### Defined in

[request.ts:80](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L80)

***

### originalUrl

> **originalUrl**: `string`

#### TODO

write info

#### Defined in

[request.ts:74](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L74)

***

### params

> `readonly` **params**: `object`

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

[request.ts:55](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L55)

***

### path

> **path**: `string`

Provides the current path of the request.

#### See

[server.use](../wiki/Class.server#use)

#### Defined in

[request.ts:30](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L30)

***

### query

> `readonly` **query**: `URLSearchParams`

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

[request.ts:69](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L69)

***

### routeStack

> **routeStack**: [`route`](../wiki/toastiebun.TypeAlias.route)[]

#### TODO

write info

#### Defined in

[request.ts:39](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L39)

## Accessors

### app

> `get` **app**(): [`server`](../wiki/Class.server)

Represents the toastiebun [server](../wiki/Class.server) that is serving the request.

#### See

[server](../wiki/Class.server)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[request.ts:140](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L140)

***

### fresh

> `get` **fresh**(): `boolean`

Represents whether the clients cache should or shouldn't be updated

If `true`, the client is indicating that it may have the content requested in its cache

When a client sends the Cache-Control: no-cache request header to indicate an end-
to-end reload request. Further details for how cache validation works can be found in
the HTTP/1.1 Caching Specification [https://tools.ietf.org/html/rfc7234](https://tools.ietf.org/html/rfc7234).

#### See

[stale](../wiki/Class.request#stale)

#### Returns

`boolean`

#### Defined in

[request.ts:152](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L152)

***

### headers

> `get` **headers**(): `Headers`

HTTP Headers of the request.
[https://datatracker.ietf.org/doc/html/rfc2616#autoid-33](https://datatracker.ietf.org/doc/html/rfc2616#autoid-33)

#### Returns

`Headers`

#### Defined in

[request.ts:123](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L123)

***

### ip

> `get` **ip**(): `RequestDestination`

Internet Protocal Address of the request.

#### Returns

`RequestDestination`

#### Defined in

[request.ts:134](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L134)

***

### method

> `get` **method**(): [`method`](../wiki/toastiebun.TypeAlias.method)

HTTP Method of the request.

#### Returns

[`method`](../wiki/toastiebun.TypeAlias.method)

#### Defined in

[request.ts:128](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L128)

***

### stale

> `get` **stale**(): `boolean`

Represents whether the clients cache should or shouldn't be updated

If `true`, the client is indicating that it may have content in its cache that is out of date

When a client sends the Cache-Control: no-cache request header to indicate an end-
to-end reload request. Further details for how cache validation works can be found in
the HTTP/1.1 Caching Specification [https://tools.ietf.org/html/rfc7234](https://tools.ietf.org/html/rfc7234).

#### See

[fresh](../wiki/Class.request#fresh)

#### Returns

`boolean`

#### Defined in

[request.ts:164](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L164)

## Methods

### json()

> **json**(): `Promise`\<`unknown`\>

Returns json as a promise

#### Returns

`Promise`\<`unknown`\>

#### Example

```ts
const body = await req.json()
console.log(json);
```

#### Defined in

[request.ts:184](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L184)

***

### routeTrace()

> **routeTrace**(): `string`[]

#### Returns

`string`[]

#### TODO

write info

#### Defined in

[request.ts:191](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L191)

***

### text()

> **text**(): `Promise`\<`string`\>

Returns text as a promise.

#### Returns

`Promise`\<`string`\>

#### Example

```ts
const body = await req.text()
console.log(body);
```

#### Defined in

[request.ts:173](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/request.ts#L173)
