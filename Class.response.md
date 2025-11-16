[**Documentation**](../wiki/Home)

***

[Documentation](../wiki/Home) / response

# Class: response

Defined in: [response.ts:13](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L13)

## Accessors

### app

#### Get Signature

```ts
get app(): server;
```

Defined in: [response.ts:37](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L37)

The parent toastiebun server

##### Returns

[`server`](../wiki/Class.server)

***

### headerSent

#### Get Signature

```ts
get headerSent(): boolean;
```

Defined in: [response.ts:44](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L44)

Indicates that request has been handled

##### Returns

`boolean`

***

### asBunResponse

#### Get Signature

```ts
get asBunResponse(): Response;
```

Defined in: [response.ts:228](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L228)

##### TODO

re implement for a more robust response build system

##### Inner

##### Returns

`Response`

## Methods

### get()

```ts
get(field): string | null;
```

Defined in: [response.ts:51](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L51)

Retrieve a header that has been added to the response;

#### Parameters

##### field

`string`

#### Returns

`string` \| `null`

***

### append()

```ts
append(field, value?): response;
```

Defined in: [response.ts:58](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L58)

Set a header value in the response

#### Parameters

##### field

`string`

##### value?

`string` | `string`[]

#### Returns

`response`

***

### cookie()

```ts
cookie(
   name, 
   value, 
   options?): response;
```

Defined in: [response.ts:72](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L72)

Set a cookie with a value

#### Parameters

##### name

`string`

##### value

`any`

##### options?

[`cookieOptions`](../wiki/toastiebun.TypeAlias.cookieOptions)

#### Returns

`response`

***

### clearCookie()

```ts
clearCookie(name): response;
```

Defined in: [response.ts:88](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L88)

Remove a cookie

#### Parameters

##### name

`string`

#### Returns

`response`

#### See

[`` `res.cookie` ``](../wiki/#cookie)

***

### disableCache()

```ts
disableCache(): response;
```

Defined in: [response.ts:104](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L104)

Forcefully tells the browser not to store a copy locally for caching reasons.

Sets the `Cache-Control` header to `no-store`

#### Returns

`response`

***

### status()

```ts
status(code): response;
```

Defined in: [response.ts:115](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L115)

Sets the HTTP status code of the response.

#### Parameters

##### code

[`HTTPStatus`](../wiki/toastiebun.Enumeration.HTTPStatus)

#### Returns

`response`

#### See

[HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)

***

### end()

```ts
end(): boolean;
```

Defined in: [response.ts:124](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L124)

Marks that the request is finished being processed

#### Returns

`boolean`

***

### send()

```ts
send(body): boolean;
```

Defined in: [response.ts:133](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L133)

#### Parameters

##### body

`any`

#### Returns

`boolean`

***

### sendStatic()

```ts
sendStatic(path, errorCallback?): boolean;
```

Defined in: [response.ts:159](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L159)

Based on caching headers, will send only if the cached version is stale or not present

#### Parameters

##### path

`string`

##### errorCallback?

(`err?`) => `any`

#### Returns

`boolean`

***

### sendFile()

```ts
sendFile(path, errorCallback?): boolean;
```

Defined in: [response.ts:177](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L177)

Will send a file through the BunFile type.

#### Parameters

##### path

`string`

##### errorCallback?

(`err?`) => `any`

#### Returns

`boolean`

***

### type()

```ts
type(type): response;
```

Defined in: [response.ts:204](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L204)

Informs the client about the media type of the returned data.

#### Parameters

##### type

`string`

#### Returns

`response`

***

### redirect()

```ts
redirect(path, errorCallback?): boolean;
```

Defined in: [response.ts:209](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/response.ts#L209)

#### Parameters

##### path

`string`

##### errorCallback?

(`err?`) => `any`

#### Returns

`boolean`
