[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / response

# Class: response

Defined in: [response.ts:14](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L14)

## TODO

remake the #httpframe field to allow a more dynamic creation system of the bun response

## Properties

### locals

```ts
locals: object;
```

Defined in: [response.ts:23](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L23)

#### Index Signature

```ts
[key: string]: string
```

## Accessors

### app

#### Get Signature

```ts
get app(): server
```

Defined in: [response.ts:35](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L35)

##### Returns

[`server`](../wiki/Class.server)

***

### headerSent

#### Get Signature

```ts
get headerSent(): boolean
```

Defined in: [response.ts:39](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L39)

##### Returns

`boolean`

***

### asBunResponse

#### Get Signature

```ts
get asBunResponse(): Response
```

Defined in: [response.ts:223](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L223)

##### TODO

re implement for a more robust response build system

##### Inner

##### Returns

`Response`

## Methods

### get()

```ts
get(field): null | string
```

Defined in: [response.ts:43](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L43)

#### Parameters

##### field

`string`

#### Returns

`null` \| `string`

***

### append()

```ts
append(field, value?): response
```

Defined in: [response.ts:47](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L47)

#### Parameters

##### field

`string`

##### value?

`string` | `string`[]

#### Returns

[`response`](../wiki/Class.response)

***

### cookie()

```ts
cookie(
   name, 
   value, 
   options?): response
```

Defined in: [response.ts:61](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L61)

#### Parameters

##### name

`string`

##### value

`any`

##### options?

[`cookieOptions`](../wiki/toastiebun.TypeAlias.cookieOptions)

#### Returns

[`response`](../wiki/Class.response)

***

### clearCookie()

```ts
clearCookie(name): response
```

Defined in: [response.ts:74](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L74)

#### Parameters

##### name

`string`

#### Returns

[`response`](../wiki/Class.response)

***

### markNoCache()

```ts
markNoCache(): response
```

Defined in: [response.ts:88](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L88)

#### Returns

[`response`](../wiki/Class.response)

***

### status()

```ts
status(code): response
```

Defined in: [response.ts:94](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L94)

#### Parameters

##### code

[`HTTPStatus`](../wiki/toastiebun.Enumeration.HTTPStatus)

#### Returns

[`response`](../wiki/Class.response)

***

### end()

```ts
end(): boolean
```

Defined in: [response.ts:100](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L100)

#### Returns

`boolean`

***

### send()

```ts
send(body): boolean
```

Defined in: [response.ts:106](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L106)

#### Parameters

##### body

`any`

#### Returns

`boolean`

***

### sendStatic()

```ts
sendStatic(path, errorCallback?): boolean
```

Defined in: [response.ts:131](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L131)

#### Parameters

##### path

`string`

##### errorCallback?

(`err`?) => `any`

#### Returns

`boolean`

***

### sendFile()

```ts
sendFile(path, errorCallback?): boolean
```

Defined in: [response.ts:148](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L148)

#### Parameters

##### path

`string`

##### errorCallback?

(`err`?) => `any`

#### Returns

`boolean`

***

### type()

```ts
type(type): response
```

Defined in: [response.ts:173](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L173)

#### Parameters

##### type

`string`

#### Returns

[`response`](../wiki/Class.response)

***

### redirect()

```ts
redirect(path, errorCallback?): boolean
```

Defined in: [response.ts:203](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/response.ts#L203)

#### Parameters

##### path

`string`

##### errorCallback?

(`err`?) => `any`

#### Returns

`boolean`
