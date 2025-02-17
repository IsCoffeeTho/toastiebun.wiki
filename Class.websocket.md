[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / websocket

# Class: websocket

Defined in: [websocket.ts:5](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/websocket.ts#L5)

## Constructors

### new websocket()

```ts
new websocket(): websocket
```

Defined in: [websocket.ts:8](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/websocket.ts#L8)

#### Returns

[`websocket`](../wiki/Class.websocket)

## Accessors

### baseWS

#### Set Signature

```ts
set baseWS(ws): void
```

Defined in: [websocket.ts:13](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/websocket.ts#L13)

##### Parameters

###### ws

`ServerWebSocket`\<`unknown`\>

##### Returns

`void`

## Methods

### on()

```ts
on<ev>(event, fn): EventEmitter<DefaultEventMap>
```

Defined in: [websocket.ts:18](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/websocket.ts#L18)

#### Type Parameters

• **ev** *extends* keyof [`websocketEvents`](../wiki/toastiebun.Interface.websocketEvents)

#### Parameters

##### event

`ev`

##### fn

(...`args`) => `any`

#### Returns

`EventEmitter`\<`DefaultEventMap`\>

***

### once()

```ts
once<ev>(event, fn): EventEmitter<DefaultEventMap>
```

Defined in: [websocket.ts:19](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/websocket.ts#L19)

#### Type Parameters

• **ev** *extends* keyof [`websocketEvents`](../wiki/toastiebun.Interface.websocketEvents)

#### Parameters

##### event

`ev`

##### fn

(...`args`) => `any`

#### Returns

`EventEmitter`\<`DefaultEventMap`\>

***

### emit()

```ts
emit<ev>(event, ...args): boolean
```

Defined in: [websocket.ts:20](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/websocket.ts#L20)

#### Type Parameters

• **ev** *extends* keyof [`websocketEvents`](../wiki/toastiebun.Interface.websocketEvents)

#### Parameters

##### event

`ev`

##### args

...[`websocketEvents`](../wiki/toastiebun.Interface.websocketEvents)\[`ev`\]

#### Returns

`boolean`

***

### send()

```ts
send(m, compressed): boolean
```

Defined in: [websocket.ts:22](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/websocket.ts#L22)

#### Parameters

##### m

`string` | `BufferSource`

##### compressed

`boolean` = `false`

#### Returns

`boolean`

***

### close()

#### Call Signature

```ts
close(): void
```

Defined in: [websocket.ts:29](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/websocket.ts#L29)

##### Returns

`void`

#### Call Signature

```ts
close(reason?): void
```

Defined in: [websocket.ts:30](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/websocket.ts#L30)

##### Parameters

###### reason?

`string`

##### Returns

`void`

#### Call Signature

```ts
close(code?): void
```

Defined in: [websocket.ts:31](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/websocket.ts#L31)

##### Parameters

###### code?

`number`

##### Returns

`void`

#### Call Signature

```ts
close(code?, reason?): void
```

Defined in: [websocket.ts:32](https://github.com/IsCoffeeTho/toastiebun/blob/e6dd3038310b18c2a687b2d74ed11fd2c0ef5a43/src/websocket.ts#L32)

##### Parameters

###### code?

`number`

###### reason?

`string`

##### Returns

`void`
