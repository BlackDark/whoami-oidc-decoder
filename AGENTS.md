# whoami-oidc-decoder

Small Go service that decodes OIDC claims for debugging reverse-proxy authentication.

## Verify

- `mise run check`: format, vet, build, golangci-lint, and race-enabled tests.
- `mise run snapshot` after changing GoReleaser or release configuration.
- `mise run zizmor` after changing workflows.

CI runs the same checks plus actionlint and strict Renovate validation. The required gate is `check`.

## Stack

Follows https://github.com/BlackDark/agent-presets/blob/main/stack/core.md.

Deviations:
- The GoReleaser snapshot remains a separate CI job because `mise run check` covers code only.

## Git

- Conventional Commits, one topic per PR.
- Squash unless commits need separate review.
- Force-push only with `--force-with-lease` on own branches.
- Releases come from release-please: merging its release PR tags and publishes. Close and reopen that PR to start CI. GoReleaser attaches the binaries and pushes the image.
- Users get the binaries and the image. `refactor`, `docs`, `ci`, `test` and `chore` do not release.

## Boundaries

- Do not change release tags or publish images from a local session.
- Tools come from `mise.toml`; no global installs.
