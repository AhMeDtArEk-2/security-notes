# Python recon scripts

Five scripts I wrote in week 1 to look at how a site responds, instead of clicking through DevTools for every check.

They use `requests`. Only run them against systems I own or have permission to test.

## The five

**http_check.py** - sends a `GET` and prints the status code, plus the redirect chain when there is one. A request does not always land where I pointed it.

**headers_check.py** - prints the response headers and flags the security headers that are missing.

**cookies_check.py** - prints the cookies the server sets, and whether each one is `Secure`, `HttpOnly` and `SameSite`.

**methods_check.py** - asks the server which HTTP methods it allows and prints the answer.

**recon.py** - runs the four checks over a list of targets and prints one short summary per target: status code, where it redirects, which security headers are missing, and which methods are allowed.

## Two things I had to learn the hard way

`requests` identifies itself as `python-requests`, and some servers refuse that with a `403`. Sending a browser `User-Agent` fixes it.

A session keeps cookies between requests, the way a browser does. Without it every request is a stranger.
