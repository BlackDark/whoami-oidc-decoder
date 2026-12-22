# Contributing

Tooling is managed with [mise](https://mise.jdx.dev):

```sh
mise install
mise run build
mise run test
mise run lint
mise run zizmor
```

Releases are built with [goreleaser](https://goreleaser.com); pushing a
`vX.Y.Z` tag builds and publishes the multi-arch (`linux/amd64`,
`linux/arm64`) image to `ghcr.io/blackdark/whoami-oidc-decoder`.
