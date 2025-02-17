[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / response

# Class: response

Defined in: [response.ts:14](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L14)

## TODO

remake the #httpframe field to allow a more dynamic creation system of the bun response

## Properties

### locals

```ts
locals: object;
```

Defined in: [response.ts:23](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L23)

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

Defined in: [response.ts:35](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L35)

##### Returns

[`server`](../wiki/Class.server)

***

### headerSent

#### Get Signature

```ts
get headerSent(): boolean
```

Defined in: [response.ts:39](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L39)

##### Returns

`boolean`

***

### asBunResponse

#### Get Signature

```ts
get asBunResponse(): Response
```

Defined in: [response.ts:256](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L256)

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

Defined in: [response.ts:41](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L41)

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

Defined in: [response.ts:45](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L45)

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

Defined in: [response.ts:60](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L60)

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

Defined in: [response.ts:103](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L103)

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

Defined in: [response.ts:112](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L112)

#### Returns

[`response`](../wiki/Class.response)

***

### status()

```ts
status(code): response
```

Defined in: [response.ts:119](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L119)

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

Defined in: [response.ts:126](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L126)

#### Returns

`boolean`

***

### send()

```ts
send(body): boolean
```

Defined in: [response.ts:133](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L133)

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

Defined in: [response.ts:158](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L158)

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

Defined in: [response.ts:175](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L175)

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

Defined in: [response.ts:204](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L204)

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

Defined in: [response.ts:234](https://github.com/IsCoffeeTho/toastiebun/blob/2882a927bfea1a24ec9124c3bdce78faf2bf3b61/src/response.ts#L234)

#### Parameters

##### path

`string`

##### errorCallback?

(`err`?) => `any`

#### Returns

`boolean`
