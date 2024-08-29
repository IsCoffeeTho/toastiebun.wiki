[**toastiebun**](../wiki/Home) • **Docs**

***

[toastiebun](../wiki/globals) / [toastiebun](../wiki/Namespace.toastiebun) / handlerFunction

# Type Alias: handlerFunction()

> **handlerFunction**: (`req`, `res`, `next`) => `any`

HTTP Handler Function

A handler function that modifies requests and responses as HTTP requests come in.
Handler functions have access to the request `req`, response `res`, and can call
the next handler in the stack `next()`.

## Parameters

• **req**: `request`

The HTTP request object.

• **res**: `response`

The HTTP response object to modify.

• **next**: [`nextFn`](../wiki/toastiebun.TypeAlias.nextFn)

The callback function to call the next Handler (if any).

## Returns

`any`

## Defined in

[toastiebun.d.ts:86](https://github.com/IsCoffeeTho/toastiebun/blob/5a302282d0bfc78c98d8bb66c3467015c6b8d075/src/toastiebun.d.ts#L86)
