[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / [toastiebun](../wiki/Namespace.toastiebun) / handlerFunction

# Type Alias: handlerFunction()

```ts
type handlerFunction = (req, res, next) => any;
```

Defined in: [toastiebun.d.ts:286](https://github.com/IsCoffeeTho/toastiebun/blob/2ac8e58b195ea98ad4bd5d16672c79105fa5aa5e/src/toastiebun.d.ts#L286)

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
