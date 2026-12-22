<div align="center">

# whoami-oidc-decoder

**A whoami debug server that decodes the OIDC and JWT tokens your reverse proxy forwards.**<br>
It echoes the request it received and shows the header and claims of tokens sent as header values.

[![CI](https://github.com/BlackDark/whoami-oidc-decoder/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackDark/whoami-oidc-decoder/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/BlackDark/whoami-oidc-decoder)](https://github.com/BlackDark/whoami-oidc-decoder/releases/latest)
[![License](https://img.shields.io/github/license/BlackDark/whoami-oidc-decoder)](LICENSE)

[Configuration](docs/configuration.md) · [Contributing](CONTRIBUTING.md)

</div>

## Why

[traefik/whoami](https://github.com/traefik/whoami) shows which headers reach your app, but a forwarded ID token stays an unreadable string.

- **Readable claims**: the JOSE header and every claim appear next to the request headers.
- **Any header name**: a header whose whole value is a JWT is decoded, plain or as `Bearer <jwt>`.
- **Any proxy**: it only reads request headers, so it works behind any auth middleware.

Decoding is unverified (no signature check) and for display only. Never use it to make authorization decisions.

## Install

```sh
docker run -p 8080:8080 ghcr.io/blackdark/whoami-oidc-decoder:latest
curl -H "Authorization: Bearer <jwt>" http://localhost:8080/
```

Behind a reverse proxy, forward the ID or access token as a header: [docs/configuration.md](docs/configuration.md) has a traefik-oidc-auth example.

## More

- [Contributing](CONTRIBUTING.md): dev setup and tests. Issues and PRs are welcome.

---

<p align="center">
<a href="https://github.com/BlackDark/whoami-oidc-decoder/issues/new">Report a bug</a> · License: <a href="LICENSE">MIT</a>
</p>
