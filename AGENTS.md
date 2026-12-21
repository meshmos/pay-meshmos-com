# AGENTS.md — meshmos/pay-meshmos-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-meshmos-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/meshmos.com/pay-meshmos-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
