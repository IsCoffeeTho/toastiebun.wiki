[**toastiebun**](../wiki/Home) • **Docs**

***

[toastiebun](../wiki/globals) / websocket

# Class: websocket

## Constructors

### new websocket()

> **new websocket**(): [`websocket`](../wiki/Class.websocket)

#### Returns

[`websocket`](../wiki/Class.websocket)

#### Defined in

[websocket.ts:7](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/websocket.ts#L7)

## Accessors

### baseWS

> `set` **baseWS**(`ws`): `void`

#### Parameters

• **ws**: `ServerWebSocket`\<`unknown`\>

#### Defined in

[websocket.ts:12](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/websocket.ts#L12)

## Methods

### close()

#### close()

> **close**(): `void`

##### Returns

`void`

##### Defined in

[websocket.ts:28](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/websocket.ts#L28)

#### close(reason)

> **close**(`reason`?): `void`

##### Parameters

• **reason?**: `string`

##### Returns

`void`

##### Defined in

[websocket.ts:29](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/websocket.ts#L29)

#### close(code)

> **close**(`code`?): `void`

##### Parameters

• **code?**: `number`

##### Returns

`void`

##### Defined in

[websocket.ts:30](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/websocket.ts#L30)

#### close(code, reason)

> **close**(`code`?, `reason`?): `void`

##### Parameters

• **code?**: `number`

• **reason?**: `string`

##### Returns

`void`

##### Defined in

[websocket.ts:31](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/websocket.ts#L31)

***

### emit()

> **emit**(`event`, ...`args`): `boolean`

#### Parameters

• **event**: `string`

• ...**args**: `any`[]

#### Returns

`boolean`

#### Defined in

[websocket.ts:19](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/websocket.ts#L19)

***

### on()

> **on**(`event`, `fn`): `EventEmitter`\<`DefaultEventMap`\>

#### Parameters

• **event**: `string`

• **fn**

#### Returns

`EventEmitter`\<`DefaultEventMap`\>

#### Defined in

[websocket.ts:17](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/websocket.ts#L17)

***

### once()

> **once**(`event`, `fn`): `EventEmitter`\<`DefaultEventMap`\>

#### Parameters

• **event**: `string`

• **fn**

#### Returns

`EventEmitter`\<`DefaultEventMap`\>

#### Defined in

[websocket.ts:18](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/websocket.ts#L18)

***

### send()

> **send**(`m`, `compressed`): `boolean`

#### Parameters

• **m**: `string` \| `Buffer` \| `Uint8Array`

• **compressed**: `boolean` = `false`

#### Returns

`boolean`

#### Defined in

[websocket.ts:21](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/websocket.ts#L21)
