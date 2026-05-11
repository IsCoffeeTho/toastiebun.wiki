[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / [toastiebun](../wiki/Namespace.toastiebun) / ToastiebunError

# Interface: ToastiebunError

Defined in: [src/toastiebun.d.ts:12](https://github.com/IsCoffeeTho/toastiebun/blob/4b366bea5f56c7a73a5a0691c9bdbde82c16fcb7/src/toastiebun.d.ts#L12)

## Extends

- `Error`

## Properties

### status

```ts
status: number;
```

Defined in: [src/toastiebun.d.ts:14](https://github.com/IsCoffeeTho/toastiebun/blob/4b366bea5f56c7a73a5a0691c9bdbde82c16fcb7/src/toastiebun.d.ts#L14)

***

### name

```ts
name: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

```ts
Error.name
```

***

### message

```ts
message: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1077

#### Inherited from

```ts
Error.message
```

***

### stack?

```ts
optional stack?: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1078

#### Inherited from

```ts
Error.stack
```

***

### cause?

```ts
optional cause?: unknown;
```

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:26

The cause of the error.

#### Inherited from

```ts
Error.cause
```

## Methods

### constructor()

```ts
constructor(status, message): any;
```

Defined in: [src/toastiebun.d.ts:13](https://github.com/IsCoffeeTho/toastiebun/blob/4b366bea5f56c7a73a5a0691c9bdbde82c16fcb7/src/toastiebun.d.ts#L13)

The initial value of Object.prototype.constructor is the standard built-in Object constructor.

#### Parameters

##### status

`number`

##### message

`string`

#### Returns

`any`
