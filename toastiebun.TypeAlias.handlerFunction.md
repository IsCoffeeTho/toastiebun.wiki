[**toastiebun**](../wiki/Home) • **Docs**

***

[toastiebun](../wiki/globals) / [toastiebun](../wiki/Namespace.toastiebun) / handlerFunction

# Type Alias: handlerFunction()

```ts
type handlerFunction: (req, res, next) => any;
```

HTTP Handler Function

A handler function that modifies requests and responses as HTTP requests come in.
Handler functions have access to the request `req`, response `res`, and can call
the next handler in the stack `next()`.

## Parameters

• **req**: [`request`](../wiki/Class.request)

The HTTP request object.

• **res**: [`response`](../wiki/Class.response)

The HTTP response object to modify.

• **next**: [`nextFn`](../wiki/toastiebun.TypeAlias.nextFn)

The callback function to call the next Handler (if any).

## Returns

`any`

## See

[server.all](../wiki/Class.server#all)

## Defined in

[toastiebun.d.ts:89](https://github.com/IsCoffeeTho/toastiebun/blob/4ace8517997ac40f4f6215c78c49370de24e1ea4/src/toastiebun.d.ts#L89)
