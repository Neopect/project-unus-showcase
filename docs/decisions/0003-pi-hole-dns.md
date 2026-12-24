# 0003: Use Pi-hole for DNS

**Status:** in place · **Decided:** May 2026 · [All decisions](README.md)

## Context

The lab needed somewhere to keep its own DNS records, and I wanted ad and tracker blocking for the whole network.

## Options

- **The router's built-in DNS.** Nothing extra to run, but limited for managing records and blocklists, and harder to monitor.
- **Pi-hole.** Well documented, with a clear interface that covers both needs. It's another service to maintain, and the lab loses DNS if it goes down.
- **Unbound with my own blocklists.** The most control and the most setup.

## Decision

Pi-hole, in Docker on SVNET01. The router points clients to it.

## Consequences

- Local records and blocking are managed in one place, with nothing to install on each device.
- DNS is now a single point of failure. If SVNET01 is down, so is DNS. A second DNS server is part of upcoming goals.
- I can still add Unbound behind Pi-hole later without changing anything for clients.
