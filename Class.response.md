[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / response

# Class: response

Defined in: [src/response.ts:15](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L15)

## Properties

### body

```ts
protected body: any;
```

Defined in: [src/response.ts:16](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L16)

***

### statusCode

```ts
protected statusCode: HTTPStatus;
```

Defined in: [src/response.ts:17](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L17)

***

### headers

```ts
protected headers: Headers;
```

Defined in: [src/response.ts:18](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L18)

***

### contentType

```ts
protected contentType: string | null;
```

Defined in: [src/response.ts:19](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L19)

***

### sentHeaders

```ts
protected sentHeaders: boolean = false;
```

Defined in: [src/response.ts:20](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L20)

***

### parent

```ts
protected parent: server;
```

Defined in: [src/response.ts:21](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L21)

***

### cookies

```ts
protected cookies: Map<string, cookie>;
```

Defined in: [src/response.ts:22](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L22)

***

### req

```ts
protected req: Request;
```

Defined in: [src/response.ts:23](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L23)

***

### defaultCookieOptions

```ts
protected defaultCookieOptions: cookieOptions;
```

Defined in: [src/response.ts:24](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L24)

***

### options

```ts
options: CORSOptions & object | null = null;
```

Defined in: [src/response.ts:25](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L25)

***

### InvalidHeaderAccess

```ts
static InvalidHeaderAccess: Error;
```

Defined in: [src/response.ts:311](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L311)

## Accessors

### app

#### Get Signature

```ts
get app(): server;
```

Defined in: [src/response.ts:40](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L40)

The parent toastiebun server

##### Returns

[`server`](../wiki/Class.server)

***

### headerSent

#### Get Signature

```ts
get headerSent(): boolean;
```

Defined in: [src/response.ts:47](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L47)

Indicates that request has been handled

##### Returns

`boolean`

***

### asBunResponse

#### Get Signature

```ts
get asBunResponse(): Response;
```

Defined in: [src/response.ts:243](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L243)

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

Defined in: [src/response.ts:54](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L54)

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

Defined in: [src/response.ts:61](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L61)

Set a header value in the response

#### Parameters

##### field

`string`

##### value?

`string` \| `string`[]

#### Returns

`response`

***

### cookie()

```ts
cookie(
   name, 
   value, 
   options?
): response;
```

Defined in: [src/response.ts:75](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L75)

Set a cookie with a value

#### Parameters

##### name

`string`

##### value

`any`

##### options?

[`cookieOptions`](../wiki/TypeAlias.cookieOptions)

#### Returns

`response`

***

### clearCookie()

```ts
clearCookie(name): response;
```

Defined in: [src/response.ts:91](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L91)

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

Defined in: [src/response.ts:107](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L107)

Forcefully tells the browser not to store a copy locally for caching reasons.

Sets the `Cache-Control` header to `no-store`

#### Returns

`response`

***

### status()

```ts
status(code): response;
```

Defined in: [src/response.ts:118](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L118)

Sets the HTTP status code of the response.

#### Parameters

##### code

[`HTTPStatus`](../wiki/Enumeration.HTTPStatus)

#### Returns

`response`

#### See

[HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)

***

### end()

```ts
end(): boolean;
```

Defined in: [src/response.ts:127](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L127)

Marks that the request is finished being processed

#### Returns

`boolean`

***

### error()

```ts
error(code, message): void;
```

Defined in: [src/response.ts:136](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L136)

#### Parameters

##### code

`number`

##### message

`string`

#### Returns

`void`

***

### send()

```ts
send(body): boolean;
```

Defined in: [src/response.ts:148](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L148)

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

Defined in: [src/response.ts:174](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L174)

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

Defined in: [src/response.ts:192](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L192)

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

Defined in: [src/response.ts:219](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L219)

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

Defined in: [src/response.ts:224](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/response.ts#L224)

#### Parameters

##### path

`string`

##### errorCallback?

(`err?`) => `any`

#### Returns

`boolean`
