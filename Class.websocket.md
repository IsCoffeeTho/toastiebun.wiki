[**toastiebun**](../wiki/Home)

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

[websocket.ts:8](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/websocket.ts#L8)

## Accessors

### baseWS

#### Set Signature

```ts
set baseWS(ws): void
```

##### Parameters

###### ws

`ServerWebSocket`\<`unknown`\>

##### Returns

`void`

#### Defined in

[websocket.ts:13](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/websocket.ts#L13)

## Methods

### on()

```ts
on<ev>(event, fn): EventEmitter<DefaultEventMap>
```

#### Type Parameters

• **ev** *extends* keyof [`websocketEvents`](../wiki/toastiebun.Interface.websocketEvents)

#### Parameters

##### event

`ev`

##### fn

(...`args`) => `any`

#### Returns

`EventEmitter`\<`DefaultEventMap`\>

#### Defined in

[websocket.ts:18](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/websocket.ts#L18)

***

### once()

```ts
once<ev>(event, fn): EventEmitter<DefaultEventMap>
```

#### Type Parameters

• **ev** *extends* keyof [`websocketEvents`](../wiki/toastiebun.Interface.websocketEvents)

#### Parameters

##### event

`ev`

##### fn

(...`args`) => `any`

#### Returns

`EventEmitter`\<`DefaultEventMap`\>

#### Defined in

[websocket.ts:19](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/websocket.ts#L19)

***

### emit()

```ts
emit<ev>(event, ...args): boolean
```

#### Type Parameters

• **ev** *extends* keyof [`websocketEvents`](../wiki/toastiebun.Interface.websocketEvents)

#### Parameters

##### event

`ev`

##### args

...[`websocketEvents`](../wiki/toastiebun.Interface.websocketEvents)\[`ev`\]

#### Returns

`boolean`

#### Defined in

[websocket.ts:20](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/websocket.ts#L20)

***

### send()

```ts
send(m, compressed): boolean
```

#### Parameters

##### m

`string` | `BufferSource`

##### compressed

`boolean` = `false`

#### Returns

`boolean`

#### Defined in

[websocket.ts:22](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/websocket.ts#L22)

***

### close()

#### Call Signature

```ts
close(): void
```

##### Returns

`void`

##### Defined in

[websocket.ts:29](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/websocket.ts#L29)

#### Call Signature

```ts
close(reason?): void
```

##### Parameters

###### reason?

`string`

##### Returns

`void`

##### Defined in

[websocket.ts:30](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/websocket.ts#L30)

#### Call Signature

```ts
close(code?): void
```

##### Parameters

###### code?

`number`

##### Returns

`void`

##### Defined in

[websocket.ts:31](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/websocket.ts#L31)

#### Call Signature

```ts
close(code?, reason?): void
```

##### Parameters

###### code?

`number`

###### reason?

`string`

##### Returns

`void`

##### Defined in

[websocket.ts:32](https://github.com/IsCoffeeTho/toastiebun/blob/8af8f30f30b122a50564bfbac69b25391ccaaa67/src/websocket.ts#L32)
