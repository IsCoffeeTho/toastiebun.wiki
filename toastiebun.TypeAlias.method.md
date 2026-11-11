[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / [toastiebun](../wiki/Namespace.toastiebun) / method

# Type Alias: method

```ts
type method = "GET" | "POST" | "PUT" | "PATCH" | "DELETE" | "OPTIONS" | "QUERY";
```

Defined in: [src/toastiebun.d.ts:32](https://github.com/IsCoffeeTho/toastiebun/blob/05a0aae6a8524860c27cbf1124fa0c390f65188d/src/toastiebun.d.ts#L32)

Represents HTTP methods commonly used in web development, including a catch all `"*"` and a `"MIDDLEWARE"` indicator
to express special handling

The `method` type represents standard HTTP methods as strings, such as:
- `"GET"`: The HTTP GET method retrieves data from the specified resource.
- `"POST"`: The HTTP POST method submits data to be processed to a specified resource.
- `"PUT"`: The HTTP PUT method updates a resource or creates one if it doesn't exist.
- `"DELETE"`: The HTTP DELETE method deletes a specified resource.
- `"PATCH"`: The HTTP PATCH method applies partial modifications to a resource.

## Note for Development
You may notice the missing `HEAD`, `TRACE` and `CONNECTION` methods. These methods are
purposely omitted from the Library due to them already being handled
