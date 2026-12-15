# Shopware 6 (Dockware)

Versions: Shopware 6.7.17.0 (`dockware/shopware`), PHP 8.5, Node 24

Shopware has no turnkey official image — the upstream images expect an existing
Shopware project. [Dockware](https://dockware.io) is the community-standard dev
image with Shopware already installed, so this stack is a single `up`.

    docker compose up -d
    docker compose logs -f shopware   # first boot takes ~1-2 minutes

- Storefront: http://localhost:8085
- Admin: http://localhost:8085/admin — `admin` / `shopware`
- Adminer: http://localhost:8085/adminer (server `localhost`, user `root`, pass `root`)
- Mailcatcher: http://localhost:8285
- MySQL: `localhost:33065` (`root` / `root`)
- SSH: `ssh dockware@localhost -p 2285` (pass `dockware`)

## Common tasks

    docker compose exec shopware bash          # shell (project at /var/www/html)
    docker compose exec shopware bin/console cache:clear
    docker compose exec shopware bin/console plugin:refresh

Enable Xdebug by setting `XDEBUG_ENABLED=1` in `.env` and recreating the container.

## Notes
- Both `/var/www/html` and MySQL data are in named volumes, so the shop survives
  restarts. Reset everything with `docker compose down -v`.
- To develop a plugin, add a bind mount:
  `- ./custom/plugins/MyPlugin:/var/www/html/custom/plugins/MyPlugin`
- For a production-shaped setup instead, use the official
  `ghcr.io/shopware/docker-base` images against your own Composer project.
