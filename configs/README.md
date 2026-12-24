# Configs

[Back to the overview](../README.md)

These are the files behind the lab, cleaned up for sharing. Addresses use `example.com`, and secrets are left out.

| Folder | Runs on | Notes |
| --- | --- | --- |
| [caddy](caddy) | SVAPP01 | Custom build with the Cloudflare DNS plugin |
| [vaultwarden](vaultwarden) | SVAPP01 | |
| [actual-budget](actual-budget) | SVAPP01 | |
| [linkwarden](linkwarden) | SVAPP01 | Database and search on a private network |
| [pi-hole](pi-hole) | SVNET01 | |
| [tailscale](tailscale) | SVNET01 | One system setting. Tailscale itself runs natively. |

Every app stack expects a shared Docker network that already exists. Create it once:

```bash
docker network create proxy
```

Three of the stacks read their settings from a `.env` file that isn't in this repo:

| Stack | Values it needs |
| --- | --- |
| caddy | `CLOUDFLARE_API_TOKEN`, `ACME_EMAIL` |
| linkwarden | `NEXTAUTH_URL`, `BASE_URL`, `NEXTAUTH_SECRET`, `POSTGRES_PASSWORD`, `MEILI_MASTER_KEY` |
| pi-hole | `PIPASSWORD` |

Then, in a service's folder:

```bash
docker compose config     # check the file first
docker compose up -d --build
```
