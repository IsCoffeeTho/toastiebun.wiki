[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / [toastiebun](../wiki/Namespace.toastiebun) / handlerFunction

# Type Alias: handlerFunction()

```ts
type handlerFunction = (req, res, next) => any;
```

HTTP Handler Function

A handler function that modifies requests and responses as HTTP requests come in.
Handler functions have access to the request `req`, response `res`, and can call
the next handler in the stack `next()`.

## Parameters

### req

[`request`](../wiki/Class.request)

The HTTP request object.

### res

[`response`](../wiki/Class.response)

The HTTP response object to modify.

### next

[`nextFn`](../wiki/toastiebun.TypeAlias.nextFn)

The callback function to call the next Handler (if any).

## Returns

`any`

## See

[server.all](../wiki/Class.server#all)

## Defined in

[toastiebun.d.ts:91](https://github.com/IsCoffeeTho/toastiebun/blob/daab5eda2d50c276b4a169baa77885328391ecf9/src/toastiebun.d.ts#L91)
