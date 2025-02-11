[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / response

# Class: response

Defined in: [response.ts:13](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L13)

## TODO

remake the #httpframe field to allow a more dynamic creation system of the bun response

## Properties

### locals

```ts
locals: object;
```

Defined in: [response.ts:24](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L24)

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

Defined in: [response.ts:36](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L36)

##### Returns

[`server`](../wiki/Class.server)

***

### headerSent

#### Get Signature

```ts
get headerSent(): boolean
```

Defined in: [response.ts:40](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L40)

##### Returns

`boolean`

***

### asBunResponse

#### Get Signature

```ts
get asBunResponse(): Response
```

Defined in: [response.ts:254](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L254)

##### TODO

re implement for a more robust response build system

##### Inner

##### Returns

`Response`

## Methods

### get()

```ts
get(field): null | string[]
```

Defined in: [response.ts:42](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L42)

#### Parameters

##### field

`string`

#### Returns

`null` \| `string`[]

***

### append()

```ts
append(field, value?): response
```

Defined in: [response.ts:48](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L48)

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

Defined in: [response.ts:62](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L62)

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

Defined in: [response.ts:101](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L101)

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

Defined in: [response.ts:110](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L110)

#### Returns

[`response`](../wiki/Class.response)

***

### status()

```ts
status(code): response
```

Defined in: [response.ts:117](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L117)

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

Defined in: [response.ts:124](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L124)

#### Returns

`boolean`

***

### send()

```ts
send(body): boolean
```

Defined in: [response.ts:131](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L131)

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

Defined in: [response.ts:156](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L156)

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

Defined in: [response.ts:173](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L173)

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

Defined in: [response.ts:202](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L202)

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

Defined in: [response.ts:232](https://github.com/IsCoffeeTho/toastiebun/blob/5febafe9a4d16590b784bb96dfe829354c29c78d/src/response.ts#L232)

#### Parameters

##### path

`string`

##### errorCallback?

(`err`?) => `any`

#### Returns

`boolean`
