# Contributing

Tooling is managed with [mise](https://mise.jdx.dev):

```sh
mise install
mise run build
mise run test
mise run lint
mise run zizmor
```

release-please keeps a release PR (close and reopen it to start CI). Merging it
tags `vX.Y.Z`, and [goreleaser](https://goreleaser.com) builds and publishes the multi-arch (`linux/amd64`,
`linux/arm64`) image to `ghcr.io/blackdark/whoami-oidc-decoder`.
