# Week 1 - HTTP and Networking

The goal of week 1 was to understand what actually happens between typing a URL and seeing a page, and to be able to inspect it myself instead of trusting the browser.

## What I learned

**How a page gets to me.** A request does not go straight to the server. It can be redirected, so the address I typed is not always the address that answers.

**HTTP.** The shape of a request and a response, the methods, status codes, headers and cookies. A cookie is the identity, and a session is what keeps it between requests.

**DNS.** The name has to become an IP first, and the browser does not ask DNS itself. It asks the operating system, and the OS asks the resolver.

**TCP/IP.** Four layers: application, transport, internet, network access. TCP is reliable and tracks what it sends; UDP is fast and does not. The internet layer handles IP addresses and routing.

**Security is measured by what is missing.** A missing security header is a weakness, not a vulnerability. It becomes a finding when I can show what it allows.

## What I built

Five Python scripts using `requests`: status codes and redirects, missing security headers, cookie flags, allowed HTTP methods, and one script that runs all of it over a list of targets.

A full review of networking and Python. I had forgotten most of it since university, and going back over it with the scripts made it stick.

## Mistakes that taught me the most

- A status code describes the request, not the site. 404 and 405 do not mean the site is broken.
- If the status is not 2xx, header analysis is meaningless. I was analysing an error page.
- Silence is not an answer. If the server sends no `Allow` header, that does not mean every method is allowed.
- A refused connection means not reachable from this machine at this moment, not that the port is closed.
- A name in certificate transparency logs is a historical public record, not proof that a service is live.

## Still unclear

- HTML and JavaScript. I have not studied them yet, and I could not read the example page in the room properly.
- SQL. I studied it at university and do not remember it.
- Indirect questions in English. It is "which URL it is", not "which URL is it".

## Next week

Linux, Bash and Git. The HTTP toolkit carries over and is not finished.
