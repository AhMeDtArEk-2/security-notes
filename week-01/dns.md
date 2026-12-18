# DNS

Turning a name into an IP address.

## The path

The browser does not ask DNS itself. It asks the operating system, and the OS asks the resolver. That resolver walks the hierarchy:

1. Root servers
2. The top level domain, `.com`
3. The domain's own name servers
4. The answer comes back and gets cached

## Record types

- `A` - IPv4 address
- `AAAA` - IPv6 address
- `CNAME` - an alias pointing at another name
- `MX` - mail server
- `TXT` - free text, and where SPF, DKIM and DMARC live
- `NS` - the name servers for the zone

## Why it matters for testing

- An old `A` or `CNAME` record can point at a server nobody remembers owning. That is subdomain takeover territory.
- `TXT` records tell me who is allowed to send email as the domain. That is the whole SPF story.
- A name found in certificate transparency logs is a historical public record. It is not proof that a service is live, internal, or in scope.

## Tools

`nslookup`, `dig`. `dig` gives the full answer including the record type and TTL.
