# caddy-route53

Custom Caddy image with extra modules, published as `ghcr.io/stevebuck/caddy-route53`.

## Included modules

- **route53 DNS** ([github.com/caddy-dns/route53](https://github.com/caddy-dns/route53)) — DNS-01 challenge provider for ACME certificates.
- **replace-response** ([github.com/caddyserver/replace-response](https://github.com/caddyserver/replace-response)) — rewrites response bodies.

`replace-response` is used by [stevebuck/softwarily-theme](https://github.com/stevebuck/softwarily-theme) for CSS injection. It does nothing unless a Caddyfile uses `replace`.
