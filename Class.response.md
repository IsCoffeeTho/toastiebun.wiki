[**toastiebun**](../wiki/Home) • **Docs**

***

[toastiebun](../wiki/globals) / response

# Class: response

## TODO

remake the #httpframe field to allow a more dynamic creation system of the bun response

## Properties

### locals

```ts
locals: object;
```

#### Index Signature

 \[`key`: `string`\]: `string`

#### Defined in

[response.ts:24](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L24)

## Accessors

### app

```ts
get app(): server
```

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[response.ts:36](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L36)

***

### headerSent

```ts
get headerSent(): boolean
```

#### Returns

`boolean`

#### Defined in

[response.ts:40](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L40)

***

### asBunResponse

```ts
get asBunResponse(): Response
```

#### TODO

re implement for a more robust response build system

#### Inner

#### Returns

`Response`

#### Defined in

[response.ts:243](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L243)

## Methods

### get()

```ts
get(field): null | string[]
```

#### Parameters

• **field**: `string`

#### Returns

`null` \| `string`[]

#### Defined in

[response.ts:42](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L42)

***

### append()

```ts
append(field, value?): response
```

#### Parameters

• **field**: `string`

• **value?**: `string` \| `string`[]

#### Returns

[`response`](../wiki/Class.response)

#### Defined in

[response.ts:48](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L48)

***

### cookie()

```ts
cookie(
   name, 
   value, 
   options?): response
```

#### Parameters

• **name**: `string`

• **value**: `any`

• **options?**: [`cookieOptions`](../wiki/toastiebun.TypeAlias.cookieOptions)

#### Returns

[`response`](../wiki/Class.response)

#### Defined in

[response.ts:62](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L62)

***

### clearCookie()

```ts
clearCookie(name): response
```

#### Parameters

• **name**: `string`

#### Returns

[`response`](../wiki/Class.response)

#### Defined in

[response.ts:101](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L101)

***

### markNoCache()

```ts
markNoCache(): response
```

#### Returns

[`response`](../wiki/Class.response)

#### Defined in

[response.ts:110](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L110)

***

### status()

```ts
status(code): response
```

#### Parameters

• **code**: [`HTTPStatus`](../wiki/toastiebun.Enumeration.HTTPStatus)

#### Returns

[`response`](../wiki/Class.response)

#### Defined in

[response.ts:117](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L117)

***

### end()

```ts
end(): boolean
```

#### Returns

`boolean`

#### Defined in

[response.ts:124](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L124)

***

### send()

```ts
send(body): boolean
```

#### Parameters

• **body**: `any`

#### Returns

`boolean`

#### Defined in

[response.ts:131](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L131)

***

### sendStatic()

```ts
sendStatic(path, errorCallback?): boolean
```

#### Parameters

• **path**: `string`

• **errorCallback?**

#### Returns

`boolean`

#### Defined in

[response.ts:156](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L156)

***

### sendFile()

```ts
sendFile(path, errorCallback?): boolean
```

#### Parameters

• **path**: `string`

• **errorCallback?**

#### Returns

`boolean`

#### Defined in

[response.ts:173](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L173)

***

### type()

```ts
type(type): response
```

#### Parameters

• **type**: `string`

#### Returns

[`response`](../wiki/Class.response)

#### Defined in

[response.ts:202](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L202)

***

### redirect()

```ts
redirect(path): boolean
```

#### Parameters

• **path**: `string`

#### Returns

`boolean`

#### Defined in

[response.ts:232](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/response.ts#L232)
