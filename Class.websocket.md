[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / websocket

# Class: websocket

Defined in: [src/websocket.ts:10](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/websocket.ts#L10)

## Constructors

### Constructor

```ts
new websocket(): websocket;
```

Defined in: [src/websocket.ts:13](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/websocket.ts#L13)

#### Returns

`websocket`

## Accessors

### baseWS

#### Set Signature

```ts
set baseWS(ws): void;
```

Defined in: [src/websocket.ts:18](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/websocket.ts#L18)

##### Parameters

###### ws

`ServerWebSocket`\<`unknown`\>

##### Returns

`void`

## Methods

### on()

```ts
on<ev>(event, fn): EventEmitter<any>;
```

Defined in: [src/websocket.ts:22](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/websocket.ts#L22)

#### Type Parameters

##### ev

`ev` *extends* keyof `websocketEvents`

#### Parameters

##### event

`ev`

##### fn

(...`args`) => `any`

#### Returns

`EventEmitter`\<`any`\>

***

### once()

```ts
once<ev>(event, fn): EventEmitter<any>;
```

Defined in: [src/websocket.ts:25](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/websocket.ts#L25)

#### Type Parameters

##### ev

`ev` *extends* keyof `websocketEvents`

#### Parameters

##### event

`ev`

##### fn

(...`args`) => `any`

#### Returns

`EventEmitter`\<`any`\>

***

### emit()

```ts
emit<ev>(event, ...args): boolean;
```

Defined in: [src/websocket.ts:28](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/websocket.ts#L28)

#### Type Parameters

##### ev

`ev` *extends* keyof `websocketEvents`

#### Parameters

##### event

`ev`

##### args

...`websocketEvents`\[`ev`\]

#### Returns

`boolean`

***

### send()

```ts
send(m, compressed?): boolean;
```

Defined in: [src/websocket.ts:32](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/websocket.ts#L32)

#### Parameters

##### m

`string` \| `BufferSource`

##### compressed?

`boolean` = `false`

#### Returns

`boolean`

***

### read()

```ts
read(): Promise<Buffer<ArrayBufferLike>>;
```

Defined in: [src/websocket.ts:38](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/websocket.ts#L38)

#### Returns

`Promise`\<`Buffer`\<`ArrayBufferLike`\>\>

***

### close()

#### Call Signature

```ts
close(): void;
```

Defined in: [src/websocket.ts:47](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/websocket.ts#L47)

##### Returns

`void`

#### Call Signature

```ts
close(reason?): void;
```

Defined in: [src/websocket.ts:48](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/websocket.ts#L48)

##### Parameters

###### reason?

`string`

##### Returns

`void`

#### Call Signature

```ts
close(code?): void;
```

Defined in: [src/websocket.ts:49](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/websocket.ts#L49)

##### Parameters

###### code?

`number`

##### Returns

`void`

#### Call Signature

```ts
close(code?, reason?): void;
```

Defined in: [src/websocket.ts:50](https://github.com/IsCoffeeTho/toastiebun/blob/0cf897981a3704832524af6923103fa59931254f/src/websocket.ts#L50)

##### Parameters

###### code?

`number`

###### reason?

`string`

##### Returns

`void`
