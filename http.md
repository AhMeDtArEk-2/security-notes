# HTTP

A request and a response. Everything I do in web testing starts here.

## The request

A method, a path, a version, then headers, then an optional body.

```
GET /login HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Cookie: session=abc123
```

Methods I care about: `GET`, `POST`, `PUT`, `DELETE`, `HEAD`, `OPTIONS`, `PATCH`, `TRACE`.
`OPTIONS` is how I ask a server which methods it accepts.

## The response

A status code, headers, then a body.

- `2xx` worked
- `3xx` somewhere else, follow the `Location` header
- `4xx` I asked for something wrong
- `5xx` the server broke

## Headers

The response headers are where the security posture shows. The ones worth checking for absence:

- `Content-Security-Policy`
- `X-Frame-Options`
- `Strict-Transport-Security`
- `X-Content-Type-Options`
- `Referrer-Policy`

A missing one is a weakness, not a vulnerability. It becomes a finding when I can show what it allows an attacker to do.

## Cookies

A cookie is the identity. Whoever holds it is me, as far as the server is concerned.

The three flags to look at:

- `Secure` - only sent over HTTPS
- `HttpOnly` - JavaScript cannot read it, so XSS cannot steal it
- `SameSite` - whether it is sent on cross-site requests

## Sessions

A session keeps cookies between requests, like a browser does. In Python that is `requests.Session()`.

## What I got wrong

- A status code describes the request, not the site. `404` and `405` do not mean the site is broken.
- If the status is not `2xx`, header analysis is meaningless. I was analysing an error page.
- Silence is not an answer. No `Allow` header does not mean every method is allowed.
- Some servers refuse `python-requests` with a `403`. A real browser `User-Agent` fixes it.
