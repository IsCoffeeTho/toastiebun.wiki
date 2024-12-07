[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / websocket

# Class: websocket

## Implements

- `websocketEventHandler`

## Constructors

### new websocket()

```ts
new websocket(): websocket
```

#### Returns

[`websocket`](../wiki/Class.websocket)

#### Defined in

[websocket.ts:14](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/websocket.ts#L14)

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

[websocket.ts:19](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/websocket.ts#L19)

## Methods

### on()

```ts
on(event, fn): EventEmitter<DefaultEventMap>
```

#### Parameters

##### event

`string`

##### fn

(...`args`) => `any`

#### Returns

`EventEmitter`\<`DefaultEventMap`\>

#### Implementation of

`websocketEventHandler.on`

#### Defined in

[websocket.ts:25](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/websocket.ts#L25)

***

### once()

```ts
once(event, fn): EventEmitter<DefaultEventMap>
```

#### Parameters

##### event

`string`

##### fn

(...`args`) => `any`

#### Returns

`EventEmitter`\<`DefaultEventMap`\>

#### Implementation of

`websocketEventHandler.once`

#### Defined in

[websocket.ts:26](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/websocket.ts#L26)

***

### emit()

```ts
emit(event, ...args): boolean
```

#### Parameters

##### event

`string`

##### args

...`any`[]

#### Returns

`boolean`

#### Implementation of

`websocketEventHandler.emit`

#### Defined in

[websocket.ts:27](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/websocket.ts#L27)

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

[websocket.ts:29](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/websocket.ts#L29)

***

### close()

#### Call Signature

```ts
close(): void
```

##### Returns

`void`

##### Defined in

[websocket.ts:36](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/websocket.ts#L36)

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

[websocket.ts:37](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/websocket.ts#L37)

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

[websocket.ts:38](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/websocket.ts#L38)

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

[websocket.ts:39](https://github.com/IsCoffeeTho/toastiebun/blob/f7f87c3dec39ad2b511687730fb65712959ae79b/src/websocket.ts#L39)
