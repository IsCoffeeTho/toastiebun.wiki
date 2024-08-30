[**toastiebun**](../wiki/Home) • **Docs**

***

[toastiebun](../wiki/globals) / websocket

# Class: websocket

## Constructors

### new websocket()

```ts
new websocket(): websocket
```

#### Returns

[`websocket`](../wiki/Class.websocket)

#### Defined in

[websocket.ts:7](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/websocket.ts#L7)

## Accessors

### baseWS

```ts
set baseWS(ws): void
```

#### Parameters

• **ws**: `ServerWebSocket`\<`unknown`\>

#### Defined in

[websocket.ts:12](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/websocket.ts#L12)

## Methods

### on()

```ts
on(event, fn): EventEmitter<DefaultEventMap>
```

#### Parameters

• **event**: `string`

• **fn**

#### Returns

`EventEmitter`\<`DefaultEventMap`\>

#### Defined in

[websocket.ts:17](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/websocket.ts#L17)

***

### once()

```ts
once(event, fn): EventEmitter<DefaultEventMap>
```

#### Parameters

• **event**: `string`

• **fn**

#### Returns

`EventEmitter`\<`DefaultEventMap`\>

#### Defined in

[websocket.ts:18](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/websocket.ts#L18)

***

### emit()

```ts
emit(event, ...args): boolean
```

#### Parameters

• **event**: `string`

• ...**args**: `any`[]

#### Returns

`boolean`

#### Defined in

[websocket.ts:19](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/websocket.ts#L19)

***

### send()

```ts
send(m, compressed): boolean
```

#### Parameters

• **m**: `string` \| `Buffer` \| `Uint8Array`

• **compressed**: `boolean` = `false`

#### Returns

`boolean`

#### Defined in

[websocket.ts:21](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/websocket.ts#L21)

***

### close()

#### close()

```ts
close(): void
```

##### Returns

`void`

##### Defined in

[websocket.ts:28](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/websocket.ts#L28)

#### close(reason)

```ts
close(reason?): void
```

##### Parameters

• **reason?**: `string`

##### Returns

`void`

##### Defined in

[websocket.ts:29](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/websocket.ts#L29)

#### close(code)

```ts
close(code?): void
```

##### Parameters

• **code?**: `number`

##### Returns

`void`

##### Defined in

[websocket.ts:30](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/websocket.ts#L30)

#### close(code, reason)

```ts
close(code?, reason?): void
```

##### Parameters

• **code?**: `number`

• **reason?**: `string`

##### Returns

`void`

##### Defined in

[websocket.ts:31](https://github.com/IsCoffeeTho/toastiebun/blob/8d1b42b8ca5c3bcb804c8e69c2245cd94a07b747/src/websocket.ts#L31)
