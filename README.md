# Mohamed Slimani

Senior full-stack engineer (**Laravel · Vue · Filament**) and CTO & co-founder at Fortera, based in Algeria (UTC+1).
I design, build and run production platforms for national institutions, newsrooms, retailers and logistics companies, from architecture to deployment and operations.

**Portfolio & case studies:** [slimani.dev](https://slimani.dev)

## From production

- **99.5M+ pages** served by the [Baraka News](https://slimani.dev/projects/baraka-news) newsroom platform since 2024
- **300K+ queue tickets** issued by [Skipex](https://slimani.dev/projects/skipex), with a 3.6-minute average wait
- **7,900+ orders** through [Classic Bag](https://slimani.dev/projects/classic-bag)'s shop, in-store POS and loyalty wallet
- **46K+ installs** of [filament-media-manager](https://packagist.org/packages/slimani/filament-media-manager)

## Open source

| Project | What it is |
|---|---|
| [filament-media-manager](https://github.com/slimani-dev/filament-media-manager) | Media library, folders, tags and pickers for Filament 4/5 — 46K+ Packagist installs |
| [muraqib](https://github.com/slimani-dev/muraqib) | Self-hosted homelab dashboard: tunnels, containers, monitoring (Laravel, Filament, Vue) |
| [eid-nfc-bridge](https://github.com/slimani-dev/eid-nfc-bridge) | Local HTTP bridge for reading ICAO 9303 ID cards and passports over NFC |
| [filament-quick-login](https://github.com/slimani-dev/filament-quick-login) · [filament-cookie-consent](https://github.com/slimani-dev/filament-cookie-consent) | Small Filament plugins |
| [ha-tiles](https://github.com/slimani-dev/ha-tiles) · [registry-api](https://github.com/slimani-dev/registry-api) · [.deployer](https://github.com/slimani-dev/.deployer) | Home Assistant in GNOME, a Go Docker registry proxy, Laravel Deployer recipes |

## Linux & home lab

Linux user since 2016. Daily driver: **Ubuntu 26.04 LTS** (GNOME on Wayland), kitty, PhpStorm, Docker. I write small tools for my own desk: [k631](https://github.com/slimani-dev/k631) (RGB and onboard settings for the Redragon K631 keyboard on Linux), [ha-tiles](https://github.com/slimani-dev/ha-tiles) (Home Assistant in GNOME Quick Settings), [net-label](https://github.com/slimani-dev/net-label) and [fileserve](https://github.com/slimani-dev/fileserve).

The home lab runs my sites and client demos, slimani.dev included:

- **Proxmox VE** on a Xeon E-2136 with a Quadro P4000, a 1 TB data disk and a separate backup disk; about ten LXC containers and VMs
- **No open ports:** public sites reach the lab through a **Cloudflare Tunnel**; Traefik routes inside, and an internal DNS server serves the LAN
- **Docker** host managed with Portainer and Komodo; Laravel apps shipped with [Deployer](https://github.com/slimani-dev/.deployer) to a dedicated demo container
- **Local AI:** Ollama and Open WebUI on the P4000
- **Self-hosted services:** S3-compatible object storage (RustFS), Chatwoot, Plane, Typesense, Gotenberg, Immich, Jellyfin
- **Smart home:** Home Assistant, Zigbee2MQTT and an EMQX MQTT broker
- All of it watched from [Muraqib](https://github.com/slimani-dev/muraqib), the dashboard I built for it

## Stack

PHP 8.5 · Laravel 13 · Filament 5 · Inertia · Vue 3 + TypeScript · Livewire · Tailwind CSS · Pest · MySQL · Redis · Meilisearch · Docker · Nginx · Deployer · Cloudflare · Linux

## Contact

[slimani.dev](https://slimani.dev) · [LinkedIn](https://linkedin.com/in/slimani-dev) · [X](https://x.com/SlimaniDev) · mohamed@slimani.dev
