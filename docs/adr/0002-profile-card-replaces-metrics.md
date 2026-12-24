# ADR 0002: profile-card replaces lowlighter/metrics

- Status: Accepted
- Date: 2026-12-23

## Context

[ADR 0001](0001-profile-metrics-widget.md) chose one self-generated card made with a third-party action pinned to `@latest`. That action can change behaviour at any time and is a large dependency for two small pictures. I wrote my own card generator, [profile-card](https://github.com/moisesjurad0/profile-card), which does the same job with the Python standard library only, needs no token, and fails instead of drawing a wrong number.

## Decision

Draw the card with `moisesjurad0/profile-card` (pinned to a release tag) from `.github/workflows/profile-card.yml`, configured in `profile-card.toml`. It writes `card/card-light.svg` and `card/card-dark.svg`, which the README picks with a `<picture>` element. The old workflow and its `metrics/` files are removed, so exactly one widget remains.

## Consequences

- Still no third-party runtime dependency in the page and no stored token.
- The card says what each number counts and keeps the previous picture if GitHub cannot be read.
- The data is smaller than before (public repositories, language shares and three featured projects); no private activity.
- The action is pinned to a tag, so an upstream change cannot alter the profile without a deliberate bump.

## Alternatives considered

- Keep `lowlighter/metrics`: richer data, but an unpinned moving dependency.
- No widget at all: valid, but the card is a useful at-a-glance signal.
