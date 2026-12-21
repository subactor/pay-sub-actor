# AGENTS.md — subactor/pay-sub-actor

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-sub-actor`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/sub.actor/pay-sub-actor-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
