# Linkwarden 502 behind Caddy

*November 2026 · Docker networking, Caddy, Linkwarden* · [All write-ups](README.md)

## The problem

I was deploying Linkwarden on SVAPP01 behind my Caddy reverse proxy. The DNS record, the environment file, the Caddy entry and a `proxy` network in the Compose file were all there. The site still returned **HTTP 502**.

## How I solved it

1. **Read the error.** A 502 comes from Caddy itself. That meant DNS, HTTPS and the site entry were all working, and the break was between Caddy and the app.
2. **Checked who was on the network.** `docker network inspect proxy` showed that Linkwarden wasn't on it. Compose had put it on its own default network instead, so Caddy couldn't find anything by that name.
3. **Found the cause.** My Compose file *declared* the `proxy` network at the bottom, but no service was *attached* to it.
4. **Redesigned the networks** instead of only patching the one line:

   | Container | `proxy` | `link-backend` (internal) |
   | --- | --- | --- |
   | Linkwarden | Yes | Yes |
   | Postgres | No | Yes |
   | Meilisearch | No | Yes |

5. **Checked before deploying** with `docker compose config`, then brought it up. The site loaded.
6. **Closed the extra door.** I removed the published port 3000 and confirmed the site still worked through Caddy.

The result is in [the Compose file](../../configs/linkwarden/compose.yml).


## Mistakes and dead ends

- **Declaring but not attaching.** The top-level `networks:` block only tells Compose that a network exists. Each service also has to list it.
- **I looked at the wrong thing first.** `docker network ls` shows which networks exist. `docker network inspect` shows who's on them, and that was the real question.
- **The quick fix would have broken something else.** Once a service lists its networks, it leaves the default one. If I'd attached Linkwarden to `proxy` alone, the 502 would have gone away and the database connection would have failed. So utilize both networks and keep `proxy` just for user facing services.
- **I thought Caddy needed port 3000 published.** It doesn't. They talk directly over the Docker network. All the published port did was offer an unencrypted way around Caddy.
- **My notes had drifted.** My local copy of the environment file had a typo in the domain and the server's copy didn't. I spent time chasing a problem that wasn't there. That's a big part of why I'm starting to move to Ansible.

## What I took away

- Containers find each other by name only when they share a user-defined network.
- For an app with a database, I now use two networks: the shared one for the front end, and a private internal one for everything behind it.
- Docker writes its own firewall rules for published ports, so a host firewall like `ufw` usually won't filter them. If Caddy is the front door, the apps shouldn't publish ports at all.

## References

- [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/)
- [Docker packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
- [Linkwarden environment variables](https://docs.linkwarden.app/self-hosting/environment-variables)
