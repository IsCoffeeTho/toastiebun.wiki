[**Documentation**](../wiki/Home)

***

[Documentation](../wiki/Home) / websocket

# Class: websocket

Defined in: [websocket.ts:5](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/websocket.ts#L5)

## Constructors

### Constructor

```ts
new websocket(): websocket;
```

Defined in: [websocket.ts:8](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/websocket.ts#L8)

#### Returns

`websocket`

## Accessors

### baseWS

#### Set Signature

```ts
set baseWS(ws): void;
```

Defined in: [websocket.ts:13](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/websocket.ts#L13)

##### Parameters

###### ws

`ServerWebSocket`\<`unknown`\>

##### Returns

`void`

## Methods

### on()

```ts
on<ev>(event, fn): EventEmitter<DefaultEventMap>;
```

Defined in: [websocket.ts:17](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/websocket.ts#L17)

#### Type Parameters

##### ev

`ev` *extends* keyof [`websocketEvents`](../wiki/toastiebun.Interface.websocketEvents)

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
once<ev>(event, fn): EventEmitter<DefaultEventMap>;
```

Defined in: [websocket.ts:20](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/websocket.ts#L20)

#### Type Parameters

##### ev

`ev` *extends* keyof [`websocketEvents`](../wiki/toastiebun.Interface.websocketEvents)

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
emit<ev>(event, ...args): boolean;
```

Defined in: [websocket.ts:23](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/websocket.ts#L23)

#### Type Parameters

##### ev

`ev` *extends* keyof [`websocketEvents`](../wiki/toastiebun.Interface.websocketEvents)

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
send(m, compressed): boolean;
```

Defined in: [websocket.ts:27](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/websocket.ts#L27)

#### Parameters

##### m

`string` | `BufferSource`

##### compressed

`boolean` = `false`

#### Returns

`boolean`

***

### read()

```ts
read(): Promise<Buffer<ArrayBufferLike>>;
```

Defined in: [websocket.ts:33](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/websocket.ts#L33)

#### Returns

`Promise`\<`Buffer`\<`ArrayBufferLike`\>\>

***

### close()

#### Call Signature

```ts
close(): void;
```

Defined in: [websocket.ts:42](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/websocket.ts#L42)

##### Returns

`void`

#### Call Signature

```ts
close(reason?): void;
```

Defined in: [websocket.ts:43](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/websocket.ts#L43)

##### Parameters

###### reason?

`string`

##### Returns

`void`

#### Call Signature

```ts
close(code?): void;
```

Defined in: [websocket.ts:44](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/websocket.ts#L44)

##### Parameters

###### code?

`number`

##### Returns

`void`

#### Call Signature

```ts
close(code?, reason?): void;
```

Defined in: [websocket.ts:45](https://github.com/IsCoffeeTho/toastiebun/blob/205144faefa056a7d116c81b8dbf06e796285235/src/websocket.ts#L45)

##### Parameters

###### code?

`number`

###### reason?

`string`

##### Returns

`void`
