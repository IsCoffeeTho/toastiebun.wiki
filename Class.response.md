[**toastiebun**](../wiki/Home) • **Docs**

***

[toastiebun](../wiki/globals) / response

# Class: response

## TODO

remake the #httpframe field to allow a more dynamic creation system of the bun response

## Properties

### locals

> **locals**: `object`

#### Index Signature

 \[`key`: `string`\]: `string`

#### Defined in

[response.ts:24](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L24)

## Accessors

### app

> `get` **app**(): [`server`](../wiki/Class.server)

#### Returns

[`server`](../wiki/Class.server)

#### Defined in

[response.ts:36](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L36)

***

### asBunResponse

> `get` **asBunResponse**(): `Response`

#### TODO

re implement for a more robust response build system

#### Inner

#### Returns

`Response`

#### Defined in

[response.ts:243](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L243)

***

### headerSent

> `get` **headerSent**(): `boolean`

#### Returns

`boolean`

#### Defined in

[response.ts:40](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L40)

## Methods

### append()

> **append**(`field`, `value`?): [`response`](../wiki/Class.response)

#### Parameters

• **field**: `string`

• **value?**: `string` \| `string`[]

#### Returns

[`response`](../wiki/Class.response)

#### Defined in

[response.ts:48](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L48)

***

### clearCookie()

> **clearCookie**(`name`): [`response`](../wiki/Class.response)

#### Parameters

• **name**: `string`

#### Returns

[`response`](../wiki/Class.response)

#### Defined in

[response.ts:101](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L101)

***

### cookie()

> **cookie**(`name`, `value`, `options`?): [`response`](../wiki/Class.response)

#### Parameters

• **name**: `string`

• **value**: `any`

• **options?**: [`cookieOptions`](../wiki/toastiebun.TypeAlias.cookieOptions)

#### Returns

[`response`](../wiki/Class.response)

#### Defined in

[response.ts:62](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L62)

***

### end()

> **end**(): `boolean`

#### Returns

`boolean`

#### Defined in

[response.ts:124](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L124)

***

### get()

> **get**(`field`): `null` \| `string`[]

#### Parameters

• **field**: `string`

#### Returns

`null` \| `string`[]

#### Defined in

[response.ts:42](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L42)

***

### markNoCache()

> **markNoCache**(): [`response`](../wiki/Class.response)

#### Returns

[`response`](../wiki/Class.response)

#### Defined in

[response.ts:110](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L110)

***

### redirect()

> **redirect**(`path`): `boolean`

#### Parameters

• **path**: `string`

#### Returns

`boolean`

#### Defined in

[response.ts:232](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L232)

***

### send()

> **send**(`body`): `boolean`

#### Parameters

• **body**: `any`

#### Returns

`boolean`

#### Defined in

[response.ts:131](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L131)

***

### sendFile()

> **sendFile**(`path`, `errorCallback`?): `boolean`

#### Parameters

• **path**: `string`

• **errorCallback?**

#### Returns

`boolean`

#### Defined in

[response.ts:173](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L173)

***

### sendStatic()

> **sendStatic**(`path`, `errorCallback`?): `boolean`

#### Parameters

• **path**: `string`

• **errorCallback?**

#### Returns

`boolean`

#### Defined in

[response.ts:156](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L156)

***

### status()

> **status**(`code`): [`response`](../wiki/Class.response)

#### Parameters

• **code**: [`HTTPStatus`](../wiki/toastiebun.Enumeration.HTTPStatus)

#### Returns

[`response`](../wiki/Class.response)

#### Defined in

[response.ts:117](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L117)

***

### type()

> **type**(`type`): [`response`](../wiki/Class.response)

#### Parameters

• **type**: `string`

#### Returns

[`response`](../wiki/Class.response)

#### Defined in

[response.ts:202](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/response.ts#L202)
