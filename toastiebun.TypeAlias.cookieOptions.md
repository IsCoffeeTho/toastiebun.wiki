[**toastiebun**](../wiki/Home)

***

[toastiebun](../wiki/globals) / [toastiebun](../wiki/Namespace.toastiebun) / cookieOptions

# Type Alias: cookieOptions

```ts
type cookieOptions = object;
```

Defined in: [src/toastiebun.d.ts:184](https://github.com/IsCoffeeTho/toastiebun/blob/4b366bea5f56c7a73a5a0691c9bdbde82c16fcb7/src/toastiebun.d.ts#L184)

## Properties

### domain?

```ts
optional domain?: string;
```

Defined in: [src/toastiebun.d.ts:201](https://github.com/IsCoffeeTho/toastiebun/blob/4b366bea5f56c7a73a5a0691c9bdbde82c16fcb7/src/toastiebun.d.ts#L201)

Defines the host to which the cookie will be sent.

Only the current domain can be set as the value, or a domain of a higher order unless it is a public suffix.
Setting the domain will make the cookie available to it, as well as to all its subdomains.

If omitted, the cookie is return only to the host that sent them (i.e., it becomes a "host-only cookie"). this is more restrictive than setting the
host name, as the cookie is not made available to the subdomains of the host.

Contrary to earlier specifications, leading dots in domain names (`.example.com`) are ignored.

Multiple host/domain values are *not* allowed, but if a domain *is* specified, then subdomains are always include.

---
[source](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#domaindomain-value)

***

### expires?

```ts
optional expires?: Date;
```

Defined in: [src/toastiebun.d.ts:211](https://github.com/IsCoffeeTho/toastiebun/blob/4b366bea5f56c7a73a5a0691c9bdbde82c16fcb7/src/toastiebun.d.ts#L211)

Indicates the maximum lifetime of the cookie as a Date.

If unspecified, the cookie becomes a **session cookie**. A session finishes when the client shuts down, after which the session cookie is removed.
If both `Expires` and `Max-Age` are set, `Max-Age` has precedence.

---
[source](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#expiresdate)

***

### httpOnly?

```ts
optional httpOnly?: boolean;
```

Defined in: [src/toastiebun.d.ts:220](https://github.com/IsCoffeeTho/toastiebun/blob/4b366bea5f56c7a73a5a0691c9bdbde82c16fcb7/src/toastiebun.d.ts#L220)

Forbids JavaScript from accessing the cookie, for example, though the `Document.cookie` property. Note that a cookie that has been created with
`HttpOnly` will stell be sent with JavaScript initiated requests, for example, when calling `XMLHttpRequest.send()` or `fetch()`. This mitigates
attacks against cross-site scripting ([\`XSS\`](https://developer.mozilla.org/en-US/docs/Glossary/Cross-site_scripting))

---
[source](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#httponly)

***

### maxAge?

```ts
optional maxAge?: Number;
```

Defined in: [src/toastiebun.d.ts:228](https://github.com/IsCoffeeTho/toastiebun/blob/4b366bea5f56c7a73a5a0691c9bdbde82c16fcb7/src/toastiebun.d.ts#L228)

Indicates the number of seconds until the cookie expires. A zero or negative number will expire the cookie immediately.
If both `Expires` and `Max-Age` are set, `Max-Age` has precedence.

---
[source](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#max-agenumber)

***

### path?

```ts
optional path?: toastiebun.path;
```

Defined in: [src/toastiebun.d.ts:237](https://github.com/IsCoffeeTho/toastiebun/blob/4b366bea5f56c7a73a5a0691c9bdbde82c16fcb7/src/toastiebun.d.ts#L237)

Indicates the path that *must* exist in the requested URL for the browser to send the `Cookie` header.
If omitted, this attribute defaults to the path component of the request URL.
For example, if a cookie is set by a request to `https://example.com/docs/Web/HTTP/index.html`, the default path would be `/docs/Web/HTTP/`.

---
[source](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#pathpath-value)

***

### sameSite?

```ts
optional sameSite?: boolean | "Strict" | "Lax" | "None";
```

Defined in: [src/toastiebun.d.ts:272](https://github.com/IsCoffeeTho/toastiebun/blob/4b366bea5f56c7a73a5a0691c9bdbde82c16fcb7/src/toastiebun.d.ts#L272)

Controls whether or not a cookie is sent with cross-site requests: that is, requests originating from a different site, including the scheme,
from the side that set the cookie. This provides some protection against certain cross-site attacks,
including [cross-site requests forgery (CSRF)](https://developer.mozilla.org/en-US/docs/Glossary/CSRF) attacks.

The possible attribute values are:
## `Strict`
Send the cookie only for requests originating from the same site that set the cookie.
## `Lax`
Send the cookie only for requests originating from the same site that set the cookie, and for
cross-site requests that meet both of the following criteria:
- The request is a top-level navigation: this essentially means that the request causes the URL shown in the browser's address bar to change.
  - This would exclude, for example, requests made using the [\`fetch()\`](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch) API,
	   or requests from subresources from [\`\<img\>\`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img) or
    [\`\<script\>\`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script) elements, or navigations inside
    [\`\<iframe\>\`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe) elements.
  - It would include requests made when the user clicks a link in the top-level browsing context from one site to another, or an assignment to
    [\`document.location\`](https://developer.mozilla.org/en-US/docs/Web/API/Document/location), or a
    [\`\<form\>\`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/form) submission.
- The request uses a [safe](https://developer.mozilla.org/en-US/docs/Glossary/Safe/HTTP) method: in particular, this excludes
  [\`POST\`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/POST),
  [\`PUT\`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/PUT), and
  [\`DELETE\`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/DELETE).

> [!NOTE]
> **NOTE:** When `Lax` is applied as a default, a more permissive version is used. In this more permissive version, cookies are also included in
> [\`POST\`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/POST) requests, as long as they were set no more than
> two minutes before the request was made.
## `None`
Send the cookie with both cross-site and same-site requests. the `Secure` attribute must also be sent when using this value.

---
[source](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#samesitesamesite-value)

***

### secure?

```ts
optional secure?: boolean;
```

Defined in: [src/toastiebun.d.ts:293](https://github.com/IsCoffeeTho/toastiebun/blob/4b366bea5f56c7a73a5a0691c9bdbde82c16fcb7/src/toastiebun.d.ts#L293)

Indicates that the cookie is sent to the server only when a request is made with the `https:` scheme (except on localhost),
and therefore is more resistant to [man-in-the-middle](https://developer.mozilla.org/en-US/docs/Glossary/MitM) attacks.
> [!NOTE]
> **NOTE:** Do not assume that `Secure` prevents all access to sensitive information in cookies (session keys, login details, etc.).
> Cookies with this attribute can still be read/modified either with access to the client's hard disk or from JavaScript if the
> [`HttpOnly`](../wiki/#httponly) cookie attribute is not set.
>
> ```ts
> res.cookie("secure-cookie", "super-secret-value", {
> 	secure: true,
> 	httpOnly: true,
> }).send("Secured a cookie!");
> ```
>
> Insecure sites (`http:`) cannot set cookies with the `Secure` attribute. The `https:` requirements are ignored when the `Secure` attribute
> is set by localhost.
---
[source](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#secure)
