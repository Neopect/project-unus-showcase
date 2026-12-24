# 0002: Use `home.arpa` for lab names

**Status:** in place · [All decisions](README.md)

## Context

I wanted to reach machines by name instead of memorizing IP addresses, so the lab needed a domain.

## Options

- **A real domain I own.** Works with public certificates and can't collide with anyone else. It can also leak internal names into public DNS if I misconfigure it, and it was more setup than I needed.
- **A made-up one, like `.lab` or `.home`.** Short and easy to remember, but not reserved for this. `.local` is already used by mDNS.
- **`home.arpa`.** Set aside for home networks. It's a little longer to type.

## Decision

`home.arpa`. It's reserved for home networks, so it won't conflict with public DNS.

## Consequences

- Every machine gets a name like `svnet01.home.arpa`, served by Pi-hole.
- I can't get public certificates for these names. Web apps that need trusted HTTPS use a real domain through Caddy, and the machines stay on `home.arpa`.
