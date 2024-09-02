[**toastiebun**](../wiki/Home) • **Docs**

***

[toastiebun](../wiki/globals) / [toastiebun](../wiki/Namespace.toastiebun) / method

# Type Alias: method

```ts
type method: 
  | "GET"
  | "POST"
  | "PUT"
  | "PATCH"
  | "DELETE";
```

Represents HTTP methods commonly used in web development, including a catch all `"*"` and a `"MIDDLEWARE"` indicator
to express special handling

The `method` type represents standard HTTP methods as strings, such as:
- `"GET"`: The HTTP GET method retrieves data from the specified resource.
- `"POST"`: The HTTP POST method submits data to be processed to a specified resource.
- `"PUT"`: The HTTP PUT method updates a resource or creates one if it doesn't exist.
- `"DELETE"`: The HTTP DELETE method deletes a specified resource.
- `"PATCH"`: The HTTP PATCH method applies partial modifications to a resource.

## Note for Development
You may notice the missing `HEAD`, `TRACE`, `CONNECTION` and `OPTIONS` methods. These methods are
purposely omitted from the Library due to them already being handled

## Defined in

[toastiebun.d.ts:64](https://github.com/IsCoffeeTho/toastiebun/blob/4ace8517997ac40f4f6215c78c49370de24e1ea4/src/toastiebun.d.ts#L64)
